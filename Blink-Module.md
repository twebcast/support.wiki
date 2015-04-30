## Blink will blink background color in different colors. 

Create a code module and define it as run on clients.

This code is an example for Code Model (first field)

this.randomTimes = [100,200,300,400,500]
this.randomColors = ['255,0,0', '255,255,255','0,255,0','0,0,255','0,0,0']
this.lastColor = false;

PClient.instance.modules[PClient.instance.modules.length-1] = this; 
This code is needed for the blink to work. It is pasted into code init (second field). Please note that there are two blink modes supported as described in the comment of the function called blink. The default blink randomly selects any color of the colors in the array above. The second alternative will switch between 1st and 2nd color.

//reset background color
$('div.module.code-module').css('background', 'none')    
$('body').css('background-image', 'none');

var self = this;

function doBlink() {
    var randomTime = self.randomTimes[Math.floor(Math.random() * self.randomTimes.length)];

    wait(randomTime);
};

function wait(milliseconds) {
    //do a paus

    setTimeout(function() {

        blink();

if (PClient.instance.currentModule != null && self.moduleId === PClient.instance.currentModule.moduleId){
    doBlink()

} else {

    $('body').removeAttr('style');
};


    }, milliseconds);

};

function blink() {
    //do the actual blink. choose between randomly selecting all colors in the array (uncomment first "var randomColor") or to have the blink switch between the first and second color (uncomment second var randomColor and the following six commented lines). 

    var randomColor = self.randomColors[Math.floor(Math.random() * self.randomColors.length)];
    //var randomColor = self.randomColors[0]

    //if (!self.lastColor){
      //  randomColor = self.randomColors[1]
      //  self.lastColor = true;
    //} else {
    //    self.lastColor = false;
   // }

    $('body').css('background-color', 'rgb('+randomColor+')');
};

doBlink()