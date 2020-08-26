### Setting up Plex Media Server

This guide will show you how to setup faux-tuner as the tuner card for your Plex Media Server.

To use the Live TV & DVR features with Plex Media Server, you'll need a [Plex Pass](https://www.plex.tv/plex-pass/). For the most part the setup process is similar to any other tuner card on Plex.

1. In your settings, navigate to the Live TV & DVR section and select "Set Up DVR".

2. The faux tuner card should automatically appear as `FauxTuner4Plex`.
   <br /><small>(Note the IP address that's displayed below the tuner card. You'll need it to setup the guide.)</small>

   <a target="_blank" href="https://github.com/FauxTuner/faux-tuner/blob/master/images/pms-autoadd.jpg"><img alt="Plex Screenshot" src="https://github.com/FauxTuner/faux-tuner/blob/master/images/pms-autoadd.jpg" width="320" /></a>

 >If the tuner doesn't appear automatically after a few seconds, you can try and connect manually. Enter the local IP address of the device running Faux Tuner, with the port `3130`<br /><br /><a href="https://github.com/FauxTuner/faux-tuner/blob/master/images/pms-manual.jpg" target="_blank"><img alt="Plex Screenshot" src="https://github.com/FauxTuner/faux-tuner/blob/master/images/pms-manual.jpg" width="320" /></a>

3. Once Plex connects to the tuner card, you should see a list of channels. If not, try scanning the channels a few times.

4. Select the "Use XMLTV guide on your server" option to manually enter the guide URL.

   <a href="https://github.com/FauxTuner/faux-tuner/blob/master/images/pms-guide.jpg" target="_blank"><img alt="Plex Screenshot" src="https://github.com/FauxTuner/faux-tuner/blob/master/images/pms-guide.jpg" width="640" /></a>

 >**Guide URL:** `http://192.168.X.X:3130/guide.xml`

5. Grab the popcorn, that's it! After the guide updates, navigate to the new Live TV and DVR library and binge away!

<img src="https://media.giphy.com/media/edho4s1lWEawo/giphy.gif" /> 
