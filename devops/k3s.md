/etc/systemd/system/k3s.service
/etc/systemd/system/k3s.service.env
K3S_EXEC="server --disable-agent" ı eklemek ve systemctl daemon-reexec
systemctl daemon-reload
systemctl restart k3s yapmak k3s'in yeni bir parametre alarak calismasine neden oluyor. 
k3s bir service gibi calisiyor ve her degisiklikte aslinda yeniden basliyor ve yeni parametrelerine gore calisiyor. bu sekilde environment degiskenlerine gore calisiyor. 

