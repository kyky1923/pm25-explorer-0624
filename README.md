# pm25-explorer-0624

# PM2.5 Explorer

ระบบสำรวจคุณภาพอากาศ PM2.5 ของประเทศไทย (รายวิชา 1145100 Data Science Toolbox)

## วิธีติดตั้ง
conda env create -f environment.yml

## ผู้จัดทำ
อรดี แก้วกำไร 67114540624

## แหล่งข้อมูล

- ข้อมูล: คุณภาพอากาศรายชั่วโมงจาก Air4Thai กรมควบคุมมลพิษ (https://air4thai.pcd.go.th)
- endpoint: http://air4thai.pcd.go.th/services/getNewAQI_JSON.php
- robots.txt: ตรวจเมื่อ 13 ธ.ค. 2569 ด้วย RobotFileParser ได้ can_fetch = True (เนื้อหา robots.txt: ...)
- เงื่อนไขการใช้ข้อมูล: (สรุปที่อ่านพบ)