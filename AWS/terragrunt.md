ERROR  error checking access to S3 bucket inavitas-temp-terra-states: AccessDenied: User: arn:aws:sts::831926628148:assumed-role/AWSReservedSSO_AdministratorAccess_94520e48fe558683/alican.kayikci is not authorized to perform: s3:ListBucket on resource: "arn:aws:s3:::inavitas-temp-terra-states" because no resource-based policy allows the s3:ListBucket action

Terragrunt dependency tree
	/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/staging-postgres/security-group
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/efs-csi
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/node-group-dev
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/node-group-devDataOnly
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/node-group-jenkinsci
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/node-group-staging
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/node-group-staging-tesla
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/s2s
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/common-security-group
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/nfs/ec2
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/eks
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/iam/attach_vpc_cni_role
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/s2s-turkcell
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/argocd
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/iam/attach_efs_csi_role
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/karpenter/karpenter-module
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/nginx-controller/public
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/inavitas-staging-teias-mkm-postgres/security-group
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/sonarqube/ec2
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/sonarqube/security-group
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/staging-postgres/ec2
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/nginx-controller/public-ingress
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/node-group-pmm-monitoring
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/central-monitoring-proxy/security-group
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/dts-arge-db/security-group
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/sonarqube/lb
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/ebs-csi
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/fargate
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/karpenter/karpenter-configs
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/karpenter/karpenter-controller-helm
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/nginx-controller/internal
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/dev-postgres/ec2
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/inavitas-staging-teias-mkm-postgres/ec2
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/nfs/security-group
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/pmm-monitoring-proxy/ec2
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/ec2/dts-arge-db/ec2
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/eks/alb-controller/aws-alb-controller-role
/Users/ak/Envs/terra/terragrunt/env/prod/eu-central-1/dts/vpc-endpoints


