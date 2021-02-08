##  ก่อนเริ่มการติดตั้ง  

  1. สร้่างไดเร็จทอรี่ของ Healthbot เพื่อเก็บข้อมูลที่ได้มาจาก Healthbot : `/var/local/healthbot/`  
  2. สร้างไดเร็จทอรี่เพื่่อการเก็บไฟล์ logs ของ Healthbot : `/var/lib/docker/`  

***

## ขั้นตอนในการติดตั้ง Healthbot กันเถอะ

### 1. ตรวจสอบความต้องการที่ต้องมีก่อนการติดตั้ง 
  ก่อนการติดตั้งนั้นจำเป็นต้องมีการตรวจสอบความต้องการทางด้าน Hardware และ Software ของ Healthbot เสียก่อน  

  * ความต้องการด้าน Software สำหรับ Ubuntu  

    1.1 `Ubuntu 16.04.01` (Xenial Xerus) /`18.04.04` (Bionic Beaver)  
    1.2  แก้ไขการ config ที่ไฟล์ `/etc/sysctl.conf` โดยทำการเพิ่ม `vm.max_map_count=262144` และทำการ reboot sever  

 * ความต้องการด้าน Hardware แบบ POC

    1.1  RAM: 20 GB  
    1.2  Disk space: 100 GB     
    1.3  CPU cores: 8

 * ความต้องการด้าน Network สำหรับ non-Kubernetes  

   1.1 ตั้ง Static IP ให้กับเครื่อง Server  
   1.2 SSH Server ต้องรันผ่าน Sever ได้  
   1.3 พิมพ์คำสั่ง `sysctl -w net.bridge.bridge-nf-call-iptables=1` หรือเพิ่มคำสั่ง `net.bridge.bridge-nf-call-iptables=1` ไว้ที่ไฟล์ `/etc/sysctl.conf`  


ศึกษาเพิ่มเติม [ที่นี่](https://www.juniper.net/documentation/en_US/healthbot/topics/reference/general/healthbot-prerequisites.html)  

***

### 2. การเซ็ทอุปกรณ์ Junos  

  * OpenConfig : เหมาะกับ JunosOS 16.1 หรือสูงกว่านั้น จากนั้นเซตคำสั่งนี้ลงบนอุปกรณ์ Junos  

    `set system services extension-service request-response grpc clear-text`  

  * SSH Root-Login  

    `set system services ssh root-login allow`  

  * iAgent (NETCONF) : เหมาะกับ JunosOS 11.4 หรือสูงกว่านั้น จากนั้นเซตคำสั่งนี้ลงบนอุปกรณ์ Junos  

    `set system services netconf ssh`  

  * SNMP : เซตคำสั่งนี้ลงบนอุปกรณ์ Junos  

    `set snmp community public`  

  * Syslog : เซตคำสั่งนี้ลงบนอุปกรณ์ Junos  

    `set system syslog host xxx.xxx.xxx.xxx any any`  

    `set system syslog host xxx.xxx.xxx.xxx allow-duplicates`  

    `set system syslog host xxx.xxx.xxx.xxx structured-data`  
 
    Note:  โดย xxx.xxx.xxx.xxx คือ HealthBot server  

***
### 3. ก่อนการติดตั้ง Healthbot  
   * ก่อนการติดตั้งนั้นต้องแน่ใจก่อนว่าพื้นที่ disk ต้องมีอย่างน้อย 60 GB แต่แนะนำว่าอย่างน้อย 100 GB จะดีสุด  
   * เซตตัวแปร environment  

    root@hb_server:/ export HB_EXTRA_MOUNT1=/root/.kube/config  

   * ทำให้แน่ใจว่า package ทั้งหมดใน ubuntu เป็นข้อมูลปัจจุบันด้วยคำสั่ง  

    sudo apt-get update  

   * ติดตั้ง Docker CE ด้วยคำสั่งเหล่านี้

    sudo apt-get install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common  

    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -  

    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"  

    sudo apt-get update  

    sudo apt-get install -y docker-ce docker-ce-cli containerd.io  


  * [ดาวน์โหลด Healthbot](https://support.juniper.net/support/downloads/) และ วางไฟล์ดาวน์โหลด .deb ไว้ที่ `/var/local/healthbot/`


***  
### 4. ทำการติดตั้ง .deb ด้วยคำสั่ง  

    sudo apt-get install -y /<ตำแหน่งที่วางไฟล์ .deb>/healthbot-<เวอร์ชั่นที่โหลดมา>.deb  
    
    sudo healthbot setup  

    healthbot start  


ศึกษาการติดตั้ง Healthbot เพิ่มเติมได้ [ที่นี่](https://www.juniper.net/documentation/en_US/healthbot/topics/topic-map/healthbot-install-interactive.html) 

***
  
### 5. เช็คสถานะ Healthbot  

    healthbot status  

### 6. Login เข้าสู่ระบบ  

    https://<server-IP>:8080



***

[กลับสู่หน้าเมนูหลัก](https://github.com/Budsadee-C/Healthbot-Automation/wiki/Step-By-Step-with-Healthbot#%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B9%83%E0%B8%8A%E0%B9%89%E0%B8%87%E0%B8%B2%E0%B8%99)

