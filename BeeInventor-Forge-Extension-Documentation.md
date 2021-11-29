<h1 align="center">BeeInventor Extension</h1>
<p align="center">
<img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image2.png" alt="1" width=500px/>
</p>

### 1. Credential for Autodesk Forge API
To use this extension, you will need Autodesk Developer credentials and API’s. Visit [Autodesk Forge Portal](https://forge.autodesk.com/), sign up and create an app.<br/>
Then, use `http://localhost:3000/api/forge/callback/oauth` as the Callback URL, although it is not used on a 2-legged flow. When making an app on forge, check the API’s you want to use. For this minimal viewer, please check the `Model Derivative API` and `Data Management API`. Finally take a note of the ***Client ID*** and ***Client Secret.***
<p align="center">
<img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image5.png" alt="1" width=550px/>
</p>

### 2. Setup Viewer
This step is to create a viewer in your application. Visit [BeeInventor repository](https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension) to create a minimal viewer or follow how to build a viewer from [Autodesk Forge Official.](https://learnforge.autodesk.io/#/tutorials/viewmodels)
One thing that needs to be considered in the setup viewer is the option when loading the model. Go to public/js/ForgeViewer.js. Use the following settings to keep the scale of the scene in meters.
```sh
 const beeOption = {
   applyScaling: { to: "meters" },
   globalOffset: { x: 0, y: 0, z: 0 },
   keepCurrentModels: true,
 };
 viewer.loadDocumentNode(doc, viewables, beeOption).then((i) => {
 });
```

### 3. Run the viewer and create environment.
Create `.env` file with the following variables :
```sh 
 PORT=3000
 FORGE_CLIENT_ID="Your Forge Client Id"
 FORGE_CLIENT_SECRET="Your Forge Client Secret"
 FORGE_CALLBACK_URL=http://localhost:3000/api/forge/callback/oauth
``` 

To run the program locally, use the following command:
Install dependencies with:
```sh
 npm install
``` 
Run locally :
```sh 
 npm start
``` 

### 4. Upload 3D BIM Model
Please upload the model that you will use with this extension. Here there are several APIs used, namely the Data Management API and the Model Derivative API.<br/>
How to upload models:
- Create a bucket <br/>
Buckets are spaces that are created by applications and are used to store objects for later retrieval. A bucket is owned by the application that creates it. <br/>
![](https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image8.png)


- When naming a bucket, make sure to give it a unique name that doesn't contain capital letters

- Upload the model <br/>
Right click on the bucket that you created and select the model you want to view in Forge. You could upload various kind of 3D model format in bucket.
![](https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image3.png)

- Translation Model <br/>
The Model Derivative API lets you translate a model into several types of output file formats simultaneously. Do a translation of the model to SVF format so that the model can be viewed in the browser.
![](https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image9.png)

### 5. Load The Extension
When the viewer is ready, now open the index.html file. There are several things that need to be setup.
- Load Custom Font for 3D Text
```sh 
<script src="https://lib.cdn.dasiot.site/forge/assets/font3d/Monaco_Regular.js"></script>
``` 

- Load CSS
```sh 
<script src="https://lib.cdn.dasiot.site/forge/v0.1.5/extension.min.js"></script>
```

- Load BeeInventor Extension
```sh 
<script src="https://lib.cdn.dasiot.site/forge/v0.1.5/extension.min.js"></script>
``` 

- Load Websocket CDN
```sh
<script src="https://cdn.socket.io/4.3.2/socket.io.min.js" integrity="sha384-KAZ4DtjNhLChOB/hxXuKqhMLYvx3b5MlT55xPEiNmREKRzeEm+RVPlTnAn0ajQNs" crossorigin="anonymous"></script>
```
- Below shows the expected structure :
<pre>
    | 
    |-> websocket
    |-> assets/fonts/Monaco_Regular.js
    |-> extension/main.css
    |-> extension/beeinventor-extension.js
</pre>

- After the extension module is imported, go to the public/js/ForgeViewer.js folder and **register the extension** by:
```sh
   viewer = new Autodesk.Viewing.GuiViewer3D(
     document.getElementById("forgeViewer"),
     { extensions: ["BeeInventor"] }
   );
```

## Notes : 
Make sure the up direction on the building is on the z-axis.
<p align="center">
<img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image14.png" alt="1" height=300px/>
</p>

# Guidance for Tools
<table style="padding:10px">
        <tr>
            <td><img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image6.png" alt="1" height=250px></td>
            <td>
                <strong>Object Info.</strong>
                <br />
                <p>
                    Represent tools that can provide information by clicking on 3D
                    objects in the scene.
                    The information includes:<br />
                    Worker ID, Latitude and Longitude </p>
            </td>
        </tr>
       <tr>
            <td><img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image13.png" alt="1"
                    width=420px height=320px></td>
            <td>
                <strong>Info Card.</strong>
                <br />
                <p>To display the infocard or label on a specific object clicked by the cursor.</p>
            </td>
        </tr>
       <tr>
            <td><img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image10.png" alt="1"
                    width=420px height=320px></td>
            <td>
                <strong>Transform Control.</strong>
                <br />
                <p>A tool that is used to adjust the position of a model by dragging the transform in the direction (x, y, z).</p>
            </td>
        </tr>
       <tr>
            <td><img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image1.png" alt="1"
                    width=420px height=320px></td>
            <td>
                <strong>Dark Mode.</strong>
                <br />
                <p>To switch to the night mode.</p>
            </td>
        </tr>
       <tr>
            <td><img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image4.png" alt="1"
                    width=420px height=320px></td>
            <td>
                <strong>Rotate Camera.</strong>
                <br />
                <p>Tool to be able to do a 360-degree view of the building model automatically.</p>
            </td>
        </tr>
       <tr>
            <td><img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image11.png" alt="1"
                    width=420px height=320px></td>
            <td>
                <strong>Building Setup.</strong>
                <br />
                <p>Doing setup on the building when the building is not in the center or expected location.</p>
            </td>
        </tr>
       <tr>
            <td><img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image7.png" alt="1"
                    width=420px height=320px></td>
            <td>
                <strong>Restricted Area Setup.</strong>
                <br />
                <p>Perform manual setup for restricted area such as setting location or height of the area.</p>
            </td>
        </tr>
</table>


<br/>


### Contact or Questions : 

Email : hello@beeinventor

### Website :

https://www.beeinventor.com/en/

<br/>
<br/>
<p align="right">
<img src="https://github.com/BeeInventor/Autodesk-Forge-BeeInventor-Extension/blob/main/public/assets/images/image12.png" alt="1" height=30px/>
</p>