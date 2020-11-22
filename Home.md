Welcome to the ImageSynth wiki!

Project Structure Overview
* [frmMain](frmMain) - Main GUI Form and start object, so `Private Sub Form1_Load(ByVal sender As Object, ByVal e As System.EventArgs) Handles Me.Load` is where the red thread starts
* [ImageSynth](ImageSynth) - This class generates the image by "sending" values from [generators](Generator) through all [functions](Function) to calculate a float value between 0 and 1 for each pixel. By using the results as RGB values, the color image is created in ImageSynth.OutputImage
* Folder FunctionModules - contains [Generator](Generator) and [Function](Function) modules. Every function/genarator must implement [IFunction](IFunction) and usually does this by inheriting from [FunctionBase](FunctionBase)
* Folder OGLRendering - code using [OpenTK.Graphics.ES30](https://github.com/opentk/opentk) to run a GameWindow
* ConfigManager and ConfigInstance - code to draw the modules und function on the GUI 