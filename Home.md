Welcome to the Razor-AHRS-SEN-14001 wiki!
Razor AHRS SEN-14001

All credit goes to the original coder found here: https://github.com/Razor-AHRS/razor-9dof-ahrs

All I did was change a few lines of code, the board orientation, and added some running filters. I have also added some python scripts to visualize the YPR using PyQT, so be sure to download the correct Python Libraries if you want to use this graph.

Im new to GitHub so please forgive me if something doesnt work or I havnt given proper acknowledgement or credit.

The code seems to work very well once the magnetometer is calibrated but I'm sure there are some improvements that can be made. With that said, please feel free to make improvements or suggestions and I will try to answer any questions that you have.

-> $ ls -l /dev|grep ttyACM 
-> $ sudo cp razor_imu_9dof.rules /etc/udev/rules.d " razor_imu_9dof " 
// serial port baud rate Razor_AHRS.ino #define OUTPUT__BAUD_RATE 57600

Sensor calibration Razor-AHRS Tutorial https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/Tutorial

# Standard calibration
Serial Monitor
bring up the Serial Monitor of Arduino under "Tools" → "Serial Monitor"  Set it to 57600 baud
sending the string #oc
You should now see output like this: 
accel x,y,z (min/max) = -5.00/-1.00  25.00/29.00  225.00/232.00
感測器座標定義  
X axis 指向前方(pointing forward )
Y axis 指向右方(pointing to the right)
Z axis 指向下方(pointing down)
Calibrating the accelerometer:
將 X axis 指向下方(地心)， sending the string #oc ，找到 accel x max ，必須緩慢的移動，因為 We only want pure gravity!
找到 accel x max 後 在每個方向緩慢的移動，看看 x max 有沒有變化，然後紀錄 x max 數值

# Extended magnetometer calibration
* install Processing https://processing.org/download/
* 使用 Processing https://processing.org/tutorials/gettingstarted/
``> > 
***
cd processing-xxxx
and run it:
./processing
cd processing-xxxx
and run it:
./processing
cd processing-3.3/
./processing


