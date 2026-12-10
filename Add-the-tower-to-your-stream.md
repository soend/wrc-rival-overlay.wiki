WRC rival tower serves the timing tower as a local web page. You add that page as a browser source in Streamlabs Desktop or OBS, then check it with the test tower.

## Find your browser source address

By default the address is `http://127.0.0.1:8889/`. To copy it:

- In the SimHub plugin, open **WRC rival tower** in SimHub's left menu and press **Copy** next to **Browser source address** under **STATUS**.
- In the standalone app, open the **Dashboard** tab and press **Copy** next to **Browser source address**.

## Add the browser source

The screenshots below are from Streamlabs Desktop. OBS follows the same steps with a couple of different button names, noted in the steps below.

1. Press **+** next to **Sources**.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/stream-sources-add.png" width="340" alt="The + button next to Sources in Streamlabs Desktop">

2. In Streamlabs Desktop, choose **Browser Source** under **Capture Sources** and press **Add Source**. In OBS, choose **Browser** from the menu. Give the source a name such as `rival tower` and confirm.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/stream-add-browser-source.png" width="450" alt="Browser Source under Capture Sources and the Add Source button in Streamlabs Desktop">

3. Paste the copied address into the **URL** field. Set **Width** to `1920` and **Height** to `1080`, then press **Close**, or **OK** in OBS.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/stream-browser-source-settings.png" width="320" alt="Browser Source settings with URL http://127.0.0.1:8889/, Width 1920, and Height 1080">

4. Make sure the source covers the whole scene. If your canvas is larger than 1920 by 1080, the source fills only part of it, such as the top-left quarter below:

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/stream-source-too-small.png" width="520" alt="A 1920 by 1080 browser source filling only the top-left quarter of a bigger scene">

   To fix that, right-click your `rival tower` source in the **Sources** list and choose **Transform**, then **Fit to Screen**.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/stream-fit-to-screen.png" width="600" alt="Right-click menu on rival tower in Sources, with Transform and Fit to Screen highlighted">

5. In the **Sources** list, drag the `rival tower` source above your game capture.

Right after adding the source, you will see nothing on screen. The page is transparent apart from the tower, and the tower stays hidden outside a stage. Use the test tower next to verify it.

## Check it with the test tower

1. Keep Streamlabs Desktop or OBS open on the scene that holds your browser source.
2. Turn on **Show test tower**:
   - In the SimHub plugin, tick **Show test tower** at the bottom of the **TOWER** section.
   - In the standalone app, switch on **Show test tower** on the **Dashboard** tab.
3. Within a few seconds the test tower appears in your Streamlabs Desktop or OBS preview and plays a made-up four-split stage.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/stream-test-tower.png" width="560" alt="The test tower showing in the top right of the Streamlabs Desktop preview">

4. Adjust where the tower sits and how big it looks using **Corner**, **Distance from edges, px**, and **Size** under **Appearance**. Leave the browser source itself covering the whole scene so those position settings line up with your screen edges.

   The test tower also follows **Rivals per side**, **Tower order**, **Rally standings**, and **Standings rows**, so you can check how tall the tower and standings board get with your settings.

5. Turn off **Show test tower** when you are happy with the placement. If you forget, it switches itself off as soon as a real stage starts.

## If the test tower does not appear

- Check that **Tower on** is switched on. Turning **Tower on** off hides the test tower as well as the live tower.
- Check that the browser source **URL** matches the **Browser source address** shown in WRC rival tower.
- If Streamlabs Desktop or OBS started before WRC rival tower, the browser source shows an error page until WRC rival tower is running. It recovers by itself within about 15 seconds. If it does not, open the browser source's settings and press **Refresh cache of current page**.

Next, see [[What the tower shows]] to learn how to read the gaps, colours, and standings on stream.
