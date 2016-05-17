In order to calibrate your Cardigan you need to open the file defaults.cfg and edit the variables to fit your needs.

Make sure your road frame will look only on the road, Avoid the sky line and the car hood.
![Road frame](https://getcardigan.com/assets/img/1.png)


# Variable explained

#### Calibration flag (Will be used for automatic calibration
need_to_calibrate = False
#### FPS
fps = 8
#### X value of avg center of lane
lane_center = 100

#### Left upper point of road window
x1 = 80
y1 = 220

#### Road frame size
road_height = 120
road_width = 400

#### car detection are of interest size
square_width = 40
square_height = 40

#### If the video needs to be flipped
flip = True

#### In debug mode the system will save data and output the process in real time.
debug = True
