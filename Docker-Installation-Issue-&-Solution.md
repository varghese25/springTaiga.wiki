Documented on 16-09-2024<br>



Issue during Docker installion<br>


running WSL command wsl.exe C:\WINDOWS\System32\wsl.exe -d Ubuntu uname: context deadline exceeded<br>
Restart WSL and run Docker Desktop again, or restart your machine<br>



Solution for docker installion<br>

PS C:\Users\u> wsl -l -v<br>
>><br>
  NAME              STATE           VERSION
* Ubuntu            Stopped         2
  docker-desktop    Stopped         2
PS C:\Users\u> wsl --shutdown<br>
PS C:\Users\u> wsl -d Ubuntu<br>
Welcome to Ubuntu 22.04.4 LTS (GNU/Linux 5.15.153.1-microsoft-standard-WSL2 x86_64)<br>

 * Documentation:  https://help.ubuntu.com<br>
 * Management:     https://landscape.canonical.com<br>
 * Support:        https://ubuntu.com/pro<br>

 * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s<br>
   just raised the bar for easy, resilient and secure K8s cluster deployment.<br>

   https://ubuntu.com/engage/secure-kubernetes-at-the-edge<br>

This message is shown once a day. To disable it please create the<br>
/home/varghese/.hushlogin file.<br>
varghese@DESKTOP-OODIU93:/mnt/c/Users/u$<br>
