
Gecici (1956. build)
![[Pasted image 20260224172306.png]]

npx nx test api-server --coverage --coverageReporters=lcov --passWithNoTests=true. //her appp in icine girerek calistirilacak.

npx nx test api-server --coverage --coverageReporters=lcov --passWithNoTests=true #localde testler bu sekilde baslatilmakta. ci asamasinda ise tetiklemeyi jenkins tarafinda repo yaptiktan sonra, inavitas-next-backend-sonarqube jobu calisir, job yapacagi islemleri yine https://gitlab.inavitas.com/devops/rise/jenkinsci/-/tree/main/shared-lib-pipelines?ref_type=heads adresinden alır ve icindeki tanimli fonksiyonlari da bir ust dizinden/vars altindan cagirarak moduler bir sekilde calisir. coverage alaninda jest kullanilmakta ve jest icinde ilgili gelistirme folderinda jest configleri yer alir. benzeri ayarlar yine bir fonksiyon icinde 

# Sentry
* Sentry'i jenkins icinden ilgili sourcemaplari iletmek icin kullanacagimiz jenkins groovy kodu alttaki gibi;
```
pipeline {
		// ...
    stages {
        /// ...
        stage('Notify Sentry of deployment') {
            environment {
                SENTRY_AUTH_TOKEN = credentials('sentry-auth-token')
                SENTRY_ORG = 'sample-organization-slug'
                SENTRY_PROJECT = 'sample-project-slug'
                SENTRY_ENVIRONMENT = 'production'
            }
            steps {
                // Install Sentry CLI
                sh 'command -v sentry-cli || curl -sL https://sentry.io/get-cli/ | bash'
                sh '''
                    export SENTRY_RELEASE=$(sentry-cli releases propose-version)
                    sentry-cli releases new -p $SENTRY_PROJECT $SENTRY_RELEASE
                    sentry-cli releases set-commits $SENTRY_RELEASE --auto
                    sentry-cli sourcemaps upload --release $SENTRY_RELEASE /path/to/sourcemaps
                    sentry-cli releases finalize $SENTRY_RELEASE
                    sentry-cli deploys new -e $SENTRY_ENVIRONMENT
                '''
            }
        }
    }
}
```

```
sentry-cli releases new <release>
sentry-cli releases files <release> upload-sourcemaps ./dist
sentry-cli releases finalize <release>

```

Oradan akışı çözeceğiz ve:

- Sentry upload için doğru stage’i
    
- doğru release naming’i
    
- doğru token kullanımını
    
- secure credential injection’ı

Şu an net olan: (sentry upload)

- Sentry upload docker container’da yapılmamalı
    
- node container’da yapılmalı
    
- Sonar’dan bağımsız
    
- Docker build’den önce
    
- per-app loop içinde

Muhtemel naming;
	repoName-appName@version
Bu naming zaten tag kisminda var.  
	tag.split('@')[0]
	tag.split('@')[1]

Jenkins Integration gerekli functionlar
	vars/SentryBuildReleaseName.groovy
```
def call(Map config) {

    if (!config.type) {
        error("type is required: dev or prod")
    }

    if (config.type == "dev") {
        return "${env.gitlabTargetRepoName}-dev-${env.gitlabMergeCommitSha.take(7)}"
    }

    if (config.type == "prod") {
        if (!config.version) {
            error("version is required for prod release")
        }
        return "${env.gitlabTargetRepoName}-prod-${config.version}"
    }

    error("Unknown release type")
}

```

# 2 Env Setter Function

```
def call(String releaseName) {

    if (!releaseName) {
        error("releaseName is required")
    }

    env.SENTRY_RELEASE = releaseName

    echo "SENTRY_RELEASE set to: ${env.SENTRY_RELEASE}"
}
```


# 3 Upload Function
vars/SentryUploadSourceMaps.groovy
```
def call(Map config) {

    if (!env.SENTRY_RELEASE) {
        error("SENTRY_RELEASE is not set!")
    }

    def environment = config.environment ?: "development"
    def sourceMapPath = config.sourceMapPath ?: "dist/apps"

    container('node') {
        withCredentials([string(credentialsId: 'sentry-auth-token', variable: 'SENTRY_AUTH_TOKEN')]) {

            sh """
                export SENTRY_AUTH_TOKEN=$SENTRY_AUTH_TOKEN
                export SENTRY_ORG=inavitas
                export SENTRY_PROJECT=inavitas-ui
                export SENTRY_ENVIRONMENT=${environment}

                command -v sentry-cli || curl -sL https://sentry.io/get-cli/ | bash

                sentry-cli releases new -p $SENTRY_PROJECT $SENTRY_RELEASE
                sentry-cli releases set-commits $SENTRY_RELEASE --auto

                sentry-cli sourcemaps upload \
                    --release=$SENTRY_RELEASE \
                    --url-prefix="~/" \
                    ${sourceMapPath}

                sentry-cli releases finalize $SENTRY_RELEASE
                sentry-cli deploys new -e $SENTRY_ENVIRONMENT
            """
        }
    }
}

```

# development stage yedirme
```
def releaseName = SentryBuildReleaseName(type: "dev")

SentrySetReleaseEnv(releaseName)

container('node'){
    sh """
      npm i pnpm -g
      pnpm i --no-frozen-lockfile
      git config --global --add safe.directory \$PWD

      npx nx affected -t build \
        --base \$(git rev-parse ${gitlabMergeCommitSha}^) \
        --head ${gitlabMergeCommitSha} \
        --disableNxCache
    """
}

SentryUploadSourceMaps(
    environment: "development",
    sourceMapPath: "dist/apps"
)

```

# Production Stage Yedirme
```
def imageVersion = tags[0].split('@')[1]

def releaseName = SentryBuildReleaseName(
    type: "prod",
    version: imageVersion
)

SentrySetReleaseEnv(releaseName)

container('node'){
    sh """
      npx nx affected -t build \
        --base \$(git rev-parse ${gitlabMergeCommitSha}^) \
        --head ${gitlabMergeCommitSha} \
        --disableNxCache
    """
}

SentryUploadSourceMaps(
    environment: "production",
    sourceMapPath: "dist/apps"
)

```

jnlp container volume mounts
![[Pasted image 20260302111716.png]]

Node:22 colume mounts
![[Pasted image 20260302111747.png]]

docker dind volume mounts
![[Pasted image 20260302111815.png]]

Volume mount emptyDir
![[Pasted image 20260302112019.png]]


* Yukarindaki jenkins multi-container yapili ci mekanizmasinda ayaga kalkan tüm container lar ayni emptyDir'a baglanarak ortak calisma gerceklestiriyorlar. bunu jenkins pod template de belirtilmese bile otomatik gerceklestiriyor.  Boylece ortak adim adim ayni build üzerinde sirali farkli islemler gerceklestirilebiliryor. 

Emreden gelen docker buiild scriptleri
```
# Docker Commands

## Host (proxy)  
docker build --no-cache -f Dockerfile.host.runtime -t inavitas-ui-host .

docker run --rm -p 8080:80 inavitas-ui-host

## APM  
docker build --no-cache -f Dockerfile --build-arg TARGET_APP=apm -t inavitas-ui-apm .

docker run --rm -p 8081:80 inavitas-ui-apm

## Dashboard  
docker build --no-cache -f Dockerfile --build-arg TARGET_APP=dashboard -t inavitas-ui-dashboard .

docker run --rm -p 8082:80 inavitas-ui-dashboard

## GraphicEditor  
docker build --no-cache -f Dockerfile --build-arg TARGET_APP=graphiceditor -t inavitas-ui-graphiceditor .

docker run --rm -p 8083:80 inavitas-ui-graphiceditor

## Kontrol

- curl -I [http://localhost:8080/remoteapp/apm/remoteEntry.js](http://localhost:8080/remoteapp/apm/remoteEntry.js "http://localhost:8080/remoteapp/apm/remoteentry.js")  
- curl -I [http://localhost:8080/remoteapp/dashboard/remoteEntry.js](http://localhost:8080/remoteapp/dashboard/remoteEntry.js "http://localhost:8080/remoteapp/dashboard/remoteentry.js")
```
