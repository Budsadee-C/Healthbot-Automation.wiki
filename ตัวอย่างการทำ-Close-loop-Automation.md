## ลักษณะของตัวอย่างการทำ close-loop automation  

  * จะทำการติดตาม track ข้อมูล interfaces ของอุปกรณ์ Junos  
  * เมื่อมันเกิดการ disable ขึ้นมาให้ทำการแจ้งเตือนมายัง Healthbot  
  * Healthbot จะทำงานอัตโนมัติตามโปรแกรมที่ผู้ใช้เขียนขึ้นมา อย่างนี้ตัวนี้จะทำการแก้ไข interface ที่ถูก disable ให้เป็น enable 
  * เมื่อมันได้รับการแก้ไขแล้วให้ ส่งข้อความแจ้งเตือนมายังไลน์ว่า interface นั้น enable แล้ว

### ขั้นตอนในการทำตัวอย่างนี้  
  1. สร้าง rule ขึ้นมาก่อน  

     * เริ่มต้นจาก กดปุ่ม `ADD RULE `  
     * กรอกไดเร็จทอรี่ และ ชื่อ Rule ในตัวอย่างนี้ชื่อ enforce-interfaces-state
 
       * ใน tab `Sensors` ใส่ชื่อ sensor  
          * เลือก Type ของ Sensor ในตัวอย่างนี้เราจะเลือก Open Config  
          * Sensor Path เราทำกับ interface ดังนั้นใช้ /interfaces  
          * Frequency เราจะใส่ความถี่ที่จะเกิดขั้น โดยใส่ตัวเลขและหน่วย เช่น ถ้า 15 วินาทีจะใส่ 15s เป็นต้น  

            <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/sensor.png?raw=true" height="300">

       * ใน tabs `Fields` เราจะสร้าง Files ทั้งหมด 4 ตัวได้แก่  
          * admin-status  
             * Filed type : string  
             * Field Source : Sensor  
             * Sensor : /interfaces  
             * Path : /interfaces/interface/state/admin-status  

           <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/admin-status.png?raw=true" height="400">  

          * interface-name  
             * Filed type : string  
             * Field Source : Sensor  
             * Sensor : /interfaces  
             * Path : /interfaces/interface/@name  
             * Where : /interfaces/interface/@name  
                  Operator : Regex  
                  Value : /{{interface_name}}/  

          <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/interface-name.png?raw=true" height="400">  

          * last-change  
             * Filed type : string  
             * Field Source : Sensor  
             * Sensor : /interfaces  
             * Path : /interfaces/interface/state/last-change  

          <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/last-change.png?raw=true" height="400">

          * oper-status  
             * Filed type : string  
             * Field Source : Sensor  
             * Sensor : /interfaces  
             * Path : /interfaces/interface/state/oper-status  

         <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/oper.png?raw=true" height="400">

       * ใน tabs `Variable`  
          * Variable name : interface-name  
          * Default Value : .*  
          * Type : String  

          <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/variable.png?raw=true" height="200">

       * ใน tabs Function`  
          * Function name : enable_a_disabled_interfaces  
          * Path to Function : เลือกไฟล์ python ที่ต้องการจะนำมาใช้กับ rule ตัวนี้ ซึ่งในตัวอย่างนี้คือ enable_a_disabled_interfaces.py  
                 Method Name : Method ที่จะถูกเรียกขึ้นมา ในที่นี้คือ getJunos_v2  
          * Arguments Name : interface  

         <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/function.png?raw=true" height="400">

       * ใน tabs `Trigger`  
          * Trigger Name : link-state  
          * Frequency : 15s  
          * Add terms : up-up, up-down, down-down

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/up-up.png?raw=true" height="500">  


<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/up-down.png?raw=true" height="500">  

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/down-down.png?raw=true" height="500">  


  2. เมื่อสร้าง rule แล้วให้เรากด Save & Deploy เพื่อบันทึกและกำหนดให้ rule สามารถทำงานได้  
  3. ทำการสร้าง playbook และเลือก rule ที่จะใช้ใน playbook นี้  
 
     1. กดปุ่ม `CREATE PLAYBOOK`  
     2. กรอกข้อมูลดังนี้  
         *  `Name` : ใส่ชื่อ playbook ในตัวอย่างนี้ชื่อ enable_int_state  
         *  `Synopsis` : playbook to send alert maessage into LINE chat  
         *  `Description` : playbook to send alert maessage into LINE chat  
         *  `Rules` : เลือก rule ที่เราจะใส่ในตัวอย่างนี้ เราจะใช้ rule ที่ชื่อ `enforce-interfaces-state`  
     3. กด `Save & Deploy`  

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/add-playbook-with-data.png?raw=true" height="300">  


  4. การเรียกใช้ Playbook  

     1. ไปที่ Configuration เลือก Playbooks 
     2. เลือก playbook ที่เราต้องการให้ทำงาน จาก List playbook 
     3. บน tab `Action` เลือก `Apply`  
        * `Name of Playbook instance` : ใส่ชือ instant ของ playbook ในตัวอย่างนี้ชื่อ alert  
        * `Rule : จะเอา device ตัวไหน` หรือ device group ไหนที่จะได้ใช้ playbook ตัวนี้  
        * `Variable values for Group` : จะระบุหรือไม่ระบุก็ได้
     4. กด RUN INSTANT  

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/instant.png?raw=true" height="300">
***
  


***