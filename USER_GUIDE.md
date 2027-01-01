# Hulma 3D – User Guide

## What it is

Hulma 3D turns photos into 3D models on your phone. You can scan an object, make a 3D shape from one picture, or scan a whole room. Then you can place the model on your table in AR, or save it as a 3D file.

## What you need

- An Android phone with **Chrome** installed.
- For AR (seeing models in your room): **Google Play Services for AR** from the Play Store.
- For room scans: a phone with a depth sensor feature called ARCore Depth. Most recent Samsung phones have it.
- Internet the first time you open the app. After that it works offline.

## Getting started

1. Scan the Hulma 3D QR code with your phone camera. Open the link.
2. The file **hulma-3d.apk** downloads. An APK is an Android app file.
3. Open it. If Android asks, allow **Install unknown apps** for your browser.
4. If Play Protect warns you, tap **More details**, then **Install anyway**.
5. Open **Hulma 3D** from your home screen. An example robot model appears.

You can also open the app in any browser at **gnotesamsung7-hue.github.io/hulma-3d**. The version number is shown next to the name at the top.

## Scan an object with a video (fastest)

1. Put the object on a plain background that is a different colour from it.
2. Tap **Object** at the top.
3. Tap **Continuous shoot**. Keep the phone still.
4. Tap **Start**. Turn the object slowly, following the orange dot.
5. It stops on its own after one full turn. The 3D model builds by itself.

No live camera? Tap **Record video** instead. Film the object turning one full circle. Go a little past where you started.

## Scan an object with photos

1. Tap **Object**, then the **Photos** tab.
2. Tap **Take photo**. Turn the object a little. Take the next photo.
3. Follow the ring. It shows which mark to turn to next. 24 photos is a good start.
4. Tap the **Build** tab, then **Build 3D model**.

Tip: tap **How to shoot for a good model**, then **Get turntable mat (.png)**. Print it and set your object on it.

## Check your photos

1. Tap the **Masks** tab. Each photo shows the cut-out in blue-green.
2. Move **Background difference** until the whole object is covered and nothing else is.
3. Read the **Photo check** line. It lists blurry, too bright, too dark or repeated photos.
4. Blurry and badly lit photos are skipped for you. The other photos keep their correct angles.
5. Tap **Skip** or **Use** on any photo to change this.
6. Tap **Save QA sheet (.png)** to save one picture of every photo with its checks.

If more than 1 in 5 photos are bad, Hulma skips none of them. It tells you to retake them instead.

## Read the build result

After **Build 3D model**, boxes show how it went:

- **Silhouette fit**: how well the shape matches your photos. Green "good" is what you want.
- **Photos used**: for example, "21 of 24".
- **Sealed (no holes)**: "Yes" means a 3D printer can use the shape.
- **Loose pieces**: "1" means one solid object, with no stray bits.

## Set the real size

1. Measure one side of the real object with a ruler.
2. Tap the **Export** tab.
3. Under **Size you know**, pick **Height**, **Width** or **Depth**. Type the size in cm.
4. **Model size** shows all three sides. Check them against the real object.

## Make 3D from one picture

1. Tap **Picture** at the top.
2. Tap **Choose picture** or **Take photo**.
3. Pick **Puff up the cut-out** for a toy, object or drawing. It works offline.
4. Pick **AI depth** for a face, pet or room. The first time, it downloads about 27 MB.
5. Tap **Make 3D**.

## Scan a room

1. Tap **Place** at the top.
2. Tap **Start place scan**. Allow the camera.
3. Move the phone slowly over the floor, each wall, then the furniture.
4. Dots fill in as you go. Tap **Finish** when the room looks covered.

## See a model in your room (AR)

1. Tap **View in AR**.
2. Point the camera at the floor or a table. Move it slowly until a ring appears.
3. Tap to place the model there. Tap again to move it.
4. Use **Turn** and **Size** to adjust it. **Real size** shows it 1 to 1.
5. Tap **Exit AR** when done.

## Save and share

- **Download 3D files (.zip)** saves the model for Blender, 3D viewer apps and 3D printers. It includes **qa-report.json**, a record of all the checks and the size.
- **Save snapshot (.png)** saves a picture of the model.
- Tap **Get the app** at the top to share Hulma. Use **Share link**, **Copy link**, **Save QR (.png)** or **Printable QR card**.

## Tips

- Plain background, soft light, no hard shadows.
- The object must not touch the edges of the photo.
- Turn at a steady speed. The orange dot in **Continuous shoot** helps.
- Solid, chunky objects scan best. Hollows like the inside of a cup fill in.
- For more detail, set **Photos or video frames per turn** to 36.

## If something goes wrong

- If the APK won't install, allow **Install unknown apps** for your browser, then open the file again.
- If Android says the app "conflicts" with an existing one, uninstall the old Hulma 3D once, then install again.
- If the app shows a blank page, connect to the internet and open it again.
- If **View in AR** says AR isn't available, install **Google Play Services for AR** and use Chrome.
- If **Continuous shoot** says the camera is blocked, allow camera access for Chrome in your phone's settings.
- If the model looks wrong, open the **Masks** tab and fix the cut-outs. Then build again.
- If **Silhouette fit** is not green, set **Turn direction** or **Camera height** by hand in the **Build** tab.
- If a room scan stays empty, move slower and point at textured areas. Glass and mirrors don't scan.

## Version

Hulma 3D v1.1.0, 1 January 2027.
