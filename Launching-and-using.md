## 1.) Launch (it is important to launch it via vnc on the drawbot gui because otherwise the user interface can not be created) ... this will be replaced by an automatic script

Clone repository on Drawbot Pi via vnc in a terminal
```posh
git clone https://github.com/captFuture/Drewie.git
```
Install Drewie and dependencies
```posh
cd Drewie
npm install
sudo npm run kiosk 
```
(sudo is required to access the gpio pins)

## 2.) Use
```posh
sudo npm run kiosk
```
Move the gondola to the zero position by touching the arrows on the display 
(zero position is ....)

## Configuration
* **Enter value for `D`:** measure distance between string starting points (in millimeters).
* **Enter value for `X`:** measure distance to the right from top of left string starting point to the middle of the pen (in millimeters).
* **Enter starting `Y` value:** measure distance from top of left string starting point to the middle of the pen.
* **Enter maximum drawing Canvas `X` value:** measure paperwitdh
* **Enter maximum drawing Canvas `Y` value:** measure paperheight 
(this is important for scaling the provided artwork to the size of the paper)

* Note: Values will be stored in the `config.json` file.