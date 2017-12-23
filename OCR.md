## Installation
This module contains image analysis and manipulation related classes.  
To be able to use this module, first import the [[Common]] module.  
Then add this to build.gradle of your module:
<pre><code>android {
    ...
    defaultConfig {
        ...
        <b>minSdkVersion 19</b>
        ...
    }
    ...

    <b>compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }</b>
}
dependencies {
    ...

    <b>implementation project(':ocr')</b>
}
</code></pre>

## Usage

``` java
OcrManager ocrManager = new OcrManager();
//Initialize the OcrManager
while (ocrManager.initialize(this) != 0) { // 'this' is the context
       try {
           //On first run vision library will be downloaded
           Toast.makeText(this, "Downloading library...", Toast.LENGTH_LONG).show();
           Thread.sleep(2000);
       } catch (InterruptedException e) {
           e.printStackTrace();
       }
}
Bitmap bitmap = Bitmap.createBitmap(100, 100, Bitmap.Config.ARGB_8888); //this is only a test bitmap
//Here you pass your bitmap to the ImagePreProcessor
ImagePreprocessor preproc = new ImagePreprocessor(bitmap);
                    preproc.findTicket(false, err -> {                       
                        ocrAnalyzer.getTicket(preproc, result -> {
                            //here you can access result.amount or other fields of the result object
                        });
                    });
//When you are done, call ocrManager.release()
```
If you see an error (in debug) stating that you need to ```startOcrEngine first ``` you did not initialize the manager properly.

## Classes
* [ImagePreprocessor](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/ImagePreprocessor.html)
* [OcrManager](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/OcrManager.html)