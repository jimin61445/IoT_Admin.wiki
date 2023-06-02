## Introduction
### 🎯 Goal<br>
&nbsp;- This project provides indoor navigation services using Android devices to Gachon University AI Building<br>
&nbsp;- We will provide navigation functions for the fourth and fifth floors of AI building<br>
### 🤝 Team member<br>
&nbsp;김민성
&nbsp;김선정
&nbsp;신민철
&nbsp;이지원<br>
### Github link
- [User part](https://github.com/jimin61445/IoT_User)
- [Admin part](https://github.com/jimin61445/IoT_Admin)
<br><br>
## Weekly Progress
### week 11
📋 Idea meetings and divide the work<br>
- **Admin**
  - Use firebase for server and database
  - Construct indoor map using fingerprinting
  - Member : 👑김민성, 김선정
- **User**
  - Use the A* algorithm for shortest path search
  - Use a compass to indicate direction
  - Member : 👑신민철, 이지원<br><br>

### week 12
📋 Database construction and A* algorithm implementation<br>
- **Database**<br>
&nbsp;<img src="https://github.com/jimin61445/IoT_Admin/assets/83932309/470c12fa-1673-4074-85e4-9cb852f75d23.png" width="500" height="250"> <br>
    - Store the Wi-Fi information measured for each classroom in the database<br>
    - **Stored infromation**<br>
&nbsp;⇨&nbsp;BSSID, SSID, RSSI

- **A\* algorithm**<Br>
&nbsp;1. Build a map of AiBuilding 4th, 5th floor using FloorPlanner webservice<br>
&nbsp;2. Found a shortest path by using A* algorithm and draw a path with canvas<br>
&nbsp;(Link for User app wiki 🔗[User wiki_week 12](https://github.com/jimin61445/IoT_User/wiki/12th-Week))
<br><br>

### week 13
📋 App implementation<br>
- **Checking and modifying location data**<br>
&emsp;<img src="https://github.com/jimin61445/IoT_Admin/assets/83932309/97d78131-eab4-4018-90bb-2f587612dd13.png" width="600" height="500"> <br>
&emsp;⇨ Click the location button to **check the measured Wi-Fi information** at that location<br><br>

- **Store scanned Wi-Fi information by location** <br>
&emsp;<img src="https://github.com/jimin61445/IoT_Admin/assets/83932309/252f883c-5b13-48ad-a63a-3ece7d01c8da.png" width="600" height="500"> <br>
&emsp;⇨ Select the position and press 'Start scan' to output the scan values<br>
&emsp;⇨ The scan value is automatically stored in the database at that location<br><br>

### week 14
📋 Implementing a Navigation System<br>

