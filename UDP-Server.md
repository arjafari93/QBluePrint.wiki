<html>
<body>
<img src="https://github.com/user-attachments/assets/f91888b2-a4e3-4f6f-ab9e-94695faa753e" width="400">
<!--StartFragment--><html><head></head><body><h3><strong>UDP Server</strong></h3>
<p>The <strong>UDP Server</strong> node listens for incoming messages on a user-defined port using the <strong>UDP (User Datagram Protocol)</strong>. Unlike TCP, UDP is connectionless, meaning the server does not establish a persistent connection with clients but instead receives individual packets from any sender.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<p>✅ Allows users to specify a listening <strong>port number</strong> via a spinbox.<br>
✅ Starts listening for <strong>incoming UDP packets</strong> immediately.<br>
✅ Receives messages from any sender on the specified port.<br>
✅ Outputs received messages as <strong>strings</strong>.<br>
✅ Users must manually convert the string output to other types using the <strong>Universal Converter</strong> or other processing nodes.</p>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
Port Number | The port on which the server listens for incoming UDP packets.
Output Data | The received message from any UDP sender, always in string format.


<hr>
<h3><strong>Notes</strong></h3>
<p>
💡 The <strong>output format is always a string</strong>, so use a <strong>Universal Converter</strong> if a different data type is required.</p>
</body></html><!--EndFragment-->
</body>
</html>