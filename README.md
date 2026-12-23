\# Big Data Workshop 01



\## Student Information

\- Name: Peerapat

\- Age: 20



\## Environment

\- Operating System: Windows

\- Container Platform: Docker Desktop

\- Docker Version: 29.10.2

\- Docker Compose Version: 5.8.1

\- Python Version: 3.10.12

\- Jupyter Notebook: JupyterLab



\## Lab Activities

1\. Installed Docker Desktop and Git.

2\. Created a project directory.

3\. Created a welcome.txt file.

4\. Tested Docker using hello-world.

5\. Ran an Ubuntu container.

6\. Installed and tested Python.

7\. Created a JupyterLab environment using Docker Compose.

8\. Practiced Python variables and Pandas DataFrame.



\## Files

\- docker-compose.yml

\- welcome.txt

\- notebooks/lab01\_test.ipynb



\## Result

Successfully completed Workshop 01 and tested Python and Pandas in JupyterLab.

## Workshop Questions

### 1. หากไม่ใช้ Volumes ในไฟล์ docker-compose.yml จะเกิดอะไรขึ้นกับไฟล์โค้ด Python เมื่อรัน docker compose down และ docker compose up ใหม่?

หากไม่ใช้ Volumes ไฟล์โค้ด Python ที่จัดเก็บอยู่ภายใน Container จะไม่ถูกเก็บไว้ในพื้นที่จัดเก็บข้อมูลถาวร เมื่อใช้คำสั่ง docker compose down เพื่อลบ Container ข้อมูลที่อยู่ภายใน Container อาจสูญหาย และเมื่อใช้คำสั่ง docker compose up -d เพื่อสร้าง Container ใหม่ จะไม่สามารถเรียกคืนไฟล์เดิมได้ ดังนั้น Volumes จึงมีความสำคัญในการเชื่อมต่อพื้นที่จัดเก็บข้อมูลระหว่างเครื่องหลักกับ Container เพื่อให้ข้อมูลยังคงอยู่แม้จะมีการลบและสร้าง Container ใหม่

### 2. ในโลกของ Big Data ทำไมองค์กรส่วนใหญ่จึงนิยมรันระบบประมวลผลบน Linux มากกว่า Windows?

1. ความเสถียรในการทำงาน Linux สามารถทำงานต่อเนื่องเป็นเวลานาน เหมาะสำหรับระบบประมวลผลข้อมูลขนาดใหญ่
2. ประสิทธิภาพในการใช้ทรัพยากร Linux สามารถจัดการ CPU และ RAM ได้อย่างมีประสิทธิภาพ
3. การรองรับเครื่องมือ Big Data เครื่องมือหลายประเภท เช่น Hadoop และ Spark รองรับการทำงานบน Linux ได้เป็นอย่างดี

### 3. จงอธิบายความแตกต่างระหว่าง Docker Image และ Docker Container โดยเปรียบเทียบกับแนวคิด OOP

Docker Image เปรียบเสมือน Class ในแนวคิดการเขียนโปรแกรมเชิงวัตถุ (Object-Oriented Programming: OOP) เนื่องจากเป็นต้นแบบที่กำหนดสภาพแวดล้อมและองค์ประกอบที่จำเป็นสำหรับการทำงาน

ส่วน Docker Container เปรียบเสมือน Object ที่ถูกสร้างขึ้นจาก Class โดยเป็นการนำ Docker Image มาสร้างเป็นสภาพแวดล้อมที่สามารถทำงานได้จริง และสามารถสร้าง Container หลายตัวจาก Image เดียวกันได้

## สรุปผลการทดลอง

จากการปฏิบัติการ Workshop 01 สามารถติดตั้งและใช้งาน Docker Desktop ทดลองรัน Ubuntu Container สร้างสภาพแวดล้อม JupyterLab ด้วย Docker Compose และทดลองเขียนโปรแกรม Python โดยใช้ Pandas เพื่อจัดการข้อมูลในรูปแบบ DataFrame ได้
