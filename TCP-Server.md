<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>TCP Server</strong></h3>
<img src="https://github.com/user-attachments/assets/383190ad-40d0-4cbe-aaec-237bd4d4c991" width="400">

<p>The <strong>TCP Server</strong> node acts as a communication endpoint that listens for incoming client connections on a user-defined port. Once connected, it receives messages from the client and outputs them as strings.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<p>✅ Allows users to specify a listening <strong>port number</strong> via a spinbox.<br>
✅ The server automatically starts listening on the specified port.<br>
✅ Accepts incoming client connections.<br>
✅ Receives data from the connected client and outputs it as a <strong>string message</strong>.<br>
✅ Users must manually convert the output string into the appropriate data type using the <strong>Universal Converter</strong> or other processing nodes.</p>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
Port Number | The port on which the server listens for incoming connections.
Output Data | Received message from the client, always in string format.


<hr>
<h3><strong>Example Usage</strong></h3>
<h4><strong>Scenario: Receiving Sensor Data Over TCP</strong></h4>
<p>🔹 Set the <strong>port number</strong> to <code inline="">8080</code>.<br>
🔹 A client device (e.g., another application or hardware) connects to <code inline="">localhost:8080</code> and sends data.<br>
🔹 The received data is output as a <strong>string</strong> (e.g., <code inline="">"45.67"</code>).<br>
🔹 Use the <strong>Universal Converter</strong> node to change it into a float or integer if needed.</p>
<img src="https://github.com/user-attachments/assets/c5d66ff8-9001-42bc-b8ba-412dda58faf4" width="100%">
<hr>

<h3><strong>Example Diagram</strong></h3>
<pre><code>[TCP Server] → [Universal Converter] → [Processing Node]
</code></pre>
<ul>
<li>
<p>The <strong>TCP Server</strong> receives data from a client.</p>
</li>
<li>
<p>The <strong>Universal Converter</strong> transforms the string into the required type (integer, float, etc.).</p>
</li>
<li>
<p>The <strong>Processing Node</strong> handles the converted data.</p>
</li>
</ul>
<hr>
<h3><strong>Notes</strong></h3>
<p>💡 The output format is always a <strong>string</strong>. If the client sends numerical data, it must be <strong>converted</strong> before further processing.<br>
</p>
</body></html><!--EndFragment-->
</body>
</html>