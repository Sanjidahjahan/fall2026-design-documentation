---
layout: default
title: Knicks Scoreboard Dial
---

### Artistic Vision

For this project, I combined my interest in basketball with physical computing to build a Knicks scoreboard.  I designed a Knicks scoreboard that pulls game information online and uses a servo motor to display each game's result. Rather than just showing numbers, I wanted to bring each game's result to life through a physical movement.

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/final-project.jpg" alt="Final Knicks Scoreboard Dial project">
</div>

### Design Decisions

I used an ESP32 T-Display to show the Knicks' game information. The screen displays the team names, scores, and game status. I also added a result margin so I could see how many points the Knicks won or lost by.

The display has a simple layout with the title "NYK GAME CENTER" at the top, followed by the game information.

<h4>Scoreboard Display</h4>

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/knicks-scoreboard.png" alt="Knicks scoreboard display showing game information">
</div>

### Hardware Assembly

The core components for this project are an ESP32 T-Display and an SG90 servo motor. I wired the servo to GPIO 27, so that it rotates to specific angles to physically indicate the outcome of each Knicks game. After wiring the electronics, I assembled the components and mounted them onto a 3D-printed stand, fabricated using an STL template provided by my professor, to hold the display and servo together as a single unit.

<h4>Hardware Setup</h4>

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/hardware-assembly-side.png" alt="Side view of the hardware assembly">
</div>

### 3D Modeling

To connect the servo motor to the physical scoreboard indicator, I designed a custom servo horn in Onshape. When modeling the part, I had to account for the exact dimensions and placement of the servo so the horn would fit securely onto the shaft and rotate freely without colliding with the stand or display.

[View my 3D model in Onshape](https://cad.onshape.com/documents/07e330c8527578d1b13bce04/w/20f74e2efaee1405556ac881/e/250894247e1d3a03558ff861?renderMode=0&uiState=6b17375e9a86573994d31621)

<h4>Servo Horn Design</h4>

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/onshape-front-servo-horn.png" alt="Front view of the custom servo horn">
</div>

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/onshape-back-servo-horn.png" alt="Back view of the custom servo horn">
</div>

<h4>3D Printing</h4>

Once the modeling was done, I sliced the STL files in Ultimaker Cura to prepare them for 3D printing. I adjusted the print and support settings to make sure the custom horn would print cleanly with the dimensional accuracy needed to fit onto the servo assembly.

<div class="project-media">
  <img src="../images/knicks-scoreboard-dial/cura-print-settings.jpeg" alt="Cura 3D printing settings">
</div>

### Technical Process

I programmed the ESP32 in the Arduino IDE and connected it to Wi-Fi to retrieve New York Knicks game data from the Ball Don't Lie API. Using the ArduinoJson library, the code reads the API response to pull the Knicks' score, the opponent's score, and the current game status.

To handle the outputs, I used the TFT_eSPI library to render the live scoreboard on the display and the ESP32Servo library to control the SG90 motor. Based on the game status, the servo rotates to a specific angle:

- **Knicks win:** 45°
- **Knicks loss:** 130°
- **Tie:** 0°
- **Waiting for a completed result:** 90°

This lets the scoreboard show the game information on the display screen, while the servo provides a physical way to show the result.

### Technical Challenges

One of the biggest challenges I faced was getting the API data to show up properly on the screen. I had to make sure the ESP32 stayed connected to Wi-Fi, sent the right requests, and read the game data without leaving the display blank. I also spent time testing and adjusting the servo angles in my code so the pointer actually lined up with each game result.

On the physical side, designing a servo horn that actually fit the SG90 motor took some trial and error. I adjusted the dimensions in Onshape and tweaked my slicing settings in Cura, so the final 3D print would hold onto the motor shaft securely.

<h4>Final Module 4 Project Video</h4>

<div class="project-video">
  <video autoplay muted loop playsinline controls>
    <source src="../video/knicks-scoreboard-dial/mod4-project-demo.mp4">
    Your browser does not support the video tag.
  </video>
</div>

### AI Support Used

During this project, I used ChatGPT for coding help and troubleshooting. It helped me understand different parts of my code, work through API and hardware issues, and figure out adjustments for the servo and 3D model.

A few examples of prompts I asked were:

- **"How should I size the cross-shaped cutout on the back of my 3D print so it clicks tightly onto the SG90 servo horn?"** 
- **"I'm getting too many games back from my Ball Don't Lie API call. How can I filter it and narrow it down to one team and season?"** 
- **"When my 3D-printed dial turns to show a win, loss, or tie, the label stops at a slight angle. How can I test different degree values to get each section lined up properly?"** 

### Project Repository

[Click here to view my Knicks Scoreboard Dial GitHub repository](https://github.com/Sanjidahjahan/Knicks-Scoreboard-Dial)
