# Hi, I'm Yong Jie
 
<div align="center">
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yong-jie-tan/)
[![Portfolio](https://img.shields.io/badge/Portfolio-2563eb?style=for-the-badge&logo=google-chrome&logoColor=white)](https://yongjiee.github.io)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tan_yong_jie@outlook.com)
 
</div>
 
Robotics Systems Engineering student at the Singapore Institute of Technology (SIT), graduating 2028. I work on robot software: ROS navigation, computer vision and machine learning.
 
- Two-time Medallion of Excellence, WorldSkills Singapore Mechatronics (2020, 2021)
- ROS-Industrial ROS2 Assessment, ROS2 Basics (ROS-Industrial Consortium Asia Pacific, 2026)
- Based in Singapore
 
---
 
## Skills
 
```text
Robotics        ROS1 Melodic • ROS2 Humble • Nav2 • SLAM Toolbox • RTAB-Map • Gazebo • RViz
Vision / ML     OpenCV • YOLOv8 • PyTorch • Tesseract OCR • pyzbar
Languages       Python • C • C++
Hardware        Raspberry Pi • Jetson Nano • STM32 • TurtleBot3 • AgileX LIMO
Industrial      TwinCAT PLC • Panasonic PLC/HMI (LD, SFC)
Tools           Git • Linux (Ubuntu/WSL) • SQLite
```
 
---
 
## Projects
 
### [SignWise: Singapore Road Sign Recognition](https://yongjiee.github.io/project/ai-ml)
YOLOv8 • MobileNetV3 • PyTorch • Python
 
Two-stage system that finds and names 19 types of Singapore road sign in dashcam video. A single-class YOLOv8 finds the signs and MobileNetV3 names them. Trained on our own labelled drives, split by clip to avoid leakage.
 
- F1 0.91 on held-out test, 0.73 to 0.78 on drives it never saw (day, night, fresh drive)
- Two stages beat a single YOLO on the same data, F1 0.87 against 0.61
- About 20 fps on a laptop RTX 4050
 
[Project page](https://yongjiee.github.io/project/ai-ml)
 
### [Omnidirectional Perception System (OPS)](https://github.com/YongJiee/Omnidirectional-Perception-System)
ROS2 Humble • Raspberry Pi • OpenCV • Tesseract OCR • SQLite • Python
 
Technical Lead (Software). Multi-camera warehouse scanner that identifies each package even when its barcode is damaged or missing. It reads up to six faces, combines OCR text with barcode data and writes a Universal Product Passport to SQLite.
 
- 43 of 43 test scenarios passed (10 inbound, 8 sorting, 25 resilience)
- End-to-end scan in about 2.1 to 2.9 s
- Fails safe on ambiguous products: flags for review instead of guessing
 
[Project page](https://yongjiee.github.io/project/project-4) | [Repository](https://github.com/YongJiee/Omnidirectional-Perception-System)
 
### [Autonomous Maze Escape Robot](https://github.com/YongJiee/ROS2-Autonomous-exploration)
ROS2 Humble • Nav2 • SLAM Toolbox • Gazebo • Python
 
Individual project. A TurtleBot3 maps an unknown maze with SLAM Toolbox and drives out on its own. It targets a far goal first, then switches to the exit once the LiDAR confirms it.
 
- Exit detection: 80%+ of forward LiDAR readings open for 5 s
- 4-direction recovery when stuck
- Escaped in 9 of 10 test runs
 
[Project page](https://yongjiee.github.io/project/project-3) | [Repository](https://github.com/YongJiee/ROS2-Autonomous-exploration)
 
### [Autonomous Indoor Navigation, AgileX LIMO](https://github.com/YongJiee/Systems-Engineering-Project-1-Group-6)
ROS1 Melodic • RTAB-Map • Navigation Stack • Jetson Nano • Python
 
Team leader and sole programmer in a 6-person team. Built the navigation for an AgileX LIMO across 8 randomized plots in a shared arena.
 
- RTAB-Map SLAM with AMCL localization, fusing depth camera, 2D LiDAR, IMU and wheel encoders
- Custom recovery: costmap clearing, in-place rotation, reverse escape, then return home and retry
 
[Project page](https://yongjiee.github.io/project/sep-1) | [Repository](https://github.com/YongJiee/Systems-Engineering-Project-1-Group-6)
 
---
 
## Education
 
- **B.Eng (Hons) Robotics Systems Engineering**, Singapore Institute of Technology (2024 to 2028, expected)
- **Diploma in Robotics & Mechatronics Engineering**, Nanyang Polytechnic (2019 to 2022)
 
---
 
## GitHub Stats
 
<div align="center">
 
![Top Languages](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=YongJiee&theme=github_dark&exclude=scss,css,html,javascript,typescript,markdown)
![Most Used Languages](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=YongJiee&theme=github_dark&exclude=scss,css,html,javascript,typescript,markdown)
 
</div>
 
