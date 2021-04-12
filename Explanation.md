1. Firstly, create the Java Maven Project in Eclipse. Along with the appropriate dependencies in the pom.xml file that is created. Dependencies like the Artifact ID are necessary for the detection of labels.

2. Then, in Google Cloud Console create a project and then configure app engine in that project. 

3. Go to navigation menu-> APIs & Services -> Libraries->Search for "Cloud Vision API" 
<img width="960" alt="Screenshot (149)" src="https://user-images.githubusercontent.com/38745074/114468648-ad547c80-9ba0-11eb-9410-75aba99b4182.png">

4. Click on Enable button for cloud vision API.
<img width="960" alt="Screenshot (150)" src="https://user-images.githubusercontent.com/38745074/114468652-aded1300-9ba0-11eb-90a0-b46b402782fb.png">

5. Go to navigation menu-> APIs & Services -> Credentials-> Click on Create credentials and create both API key- Json format and service account.
<img width="960" alt="Screenshot (151)" src="https://user-images.githubusercontent.com/38745074/114468958-2227b680-9ba1-11eb-8b45-6933b7747b1b.png">

6. Created Serve, Upload servlets which stores image using com.google.appengine.api.blobstore.BlobstoreService and similar other libraries. Blob is nothing but used to store images with data associated with it. Blob stands for "Binary Large Object"

7. Create Home, labels jsp files in webapp folder which displays the app working.
