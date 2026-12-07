---
layout: default
title: Knicks Scoreboard Dial
---

### Artistic Vision

For this project, I wanted to create something that combines my interest in basketball with physical computing. I designed a Knicks scoreboard that retrieves game information online and uses a servo motor to show the result of each game. My goal was to make a scoreboard that does more than display scores by giving the game result a physical movement.

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/final-project.jpg" alt="Final Knicks Scoreboard Dial project">
</div>

### Design Decisions

I used an ESP32 TTGO T-Display to show the Knicks' game information. The screen displays the team names, scores, and game status. I also added a result margin so I could see how many points the Knicks won or lost by.

The display has a simple layout with the title "NYK GAME CENTER" at the top, followed by the game information.

<h4>Scoreboard Display</h4>

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/knicks-scoreboard.png" alt="Knicks scoreboard display showing game information">
</div>

### Hardware Assembly

The main components for this project were the ESP32 TTGO T-Display and an SG90 servo motor. The servo is connected to GPIO 27 and moves to different angles depending on the Knicks' result. I assembled the components and created a custom stand to hold the display and servo together.

<h4>Hardware Setup</h4>

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/hardware-assembly-side.png" alt="Side view of the hardware assembly">
</div>

### 3D Modeling

I designed a custom servo horn and stand in Onshape to connect the servo to the physical scoreboard. I had to consider the size and placement of the servo so that the horn could fit properly and move without interfering with the rest of the design.

[View my 3D model in Onshape](https://cad.onshape.com/documents/07e330c8527578d1b13bce04/w/20f74e2efaee1405556ac881/e/250894247e1d3a03558ff861?renderMode=0&uiState=6b17375e9a86573994d31621)

<h4>Servo Horn Design</h4>

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/onshape-front-servo-horn.png" alt="Front view of the custom servo horn">
</div>

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/onshape-back-servo-horn.png" alt="Back view of the custom servo horn">
</div>

<h4>3D Printing</h4>

After finishing the design, I prepared the parts in Cura before 3D printing them. I checked the print settings to make sure the parts would print properly and fit the servo assembly.

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/cura-print-settings.jpeg" alt="Cura 3D printing settings">
</div>

### Technical Process

I programmed the ESP32 using the Arduino IDE and connected it to Wi-Fi so it could retrieve Knicks game information from the Ball Don't Lie API. I used the ArduinoJson library to read the API response and extract the Knicks' score, the opponent's score, and the game status.

The TFT_eSPI library controls the scoreboard display, which updates with the latest game information. I also used the ESP32Servo library to control the SG90 servo motor.

The servo moves to a different angle depending on the game result:

- **Knicks win:** 45°
- **Knicks loss:** 130°
- **Tie:** 0°
- **Waiting for a completed result:** 90°

This lets the scoreboard show the game information on the screen while the servo provides a physical way to represent the result.

### Technical Challenges

One challenge was getting the API information to display correctly on the screen. I had to make sure the ESP32 could connect to Wi-Fi, send the API request, and properly read the response. I also had to troubleshoot the servo positions so that each result moved to the correct angle.

Another part I had to work through was designing a servo horn that would fit the SG90 motor. I used Onshape to adjust the design and Cura to prepare it for printing.

<h4>Final Module 4 Project Video</h4>

<div class="project-video">
  <video autoplay muted loop playsinline controls>
    <source src="../video/knicks-scoreboard-dial/mod4-project-demo.mp4">
    Your browser does not support the video tag.
  </video>
</div>

### AI Support Used

I used ChatGPT for coding assistance and troubleshooting during this project. It helped me understand parts of my code, work through API and hardware issues, and make adjustments to the servo and 3D model.

Some examples of prompts I used were: "How should I measure and size my custom servo horn so it fits the SG90 servo?" and "How can I filter the Ball Don't Lie API to retrieve only the Knicks' game information for the current season?"

I also asked, "How can I troubleshoot the servo angles for Knicks wins, losses, and ties so it moves to the correct position for each result?" I used the suggestions to make changes and tested them with my project.

### Project Repository

[Click here to view the Knicks Scoreboard Dial GitHub repository](https://github.com/Sanjidahjahan/Knicks-Scoreboard-Dial)
