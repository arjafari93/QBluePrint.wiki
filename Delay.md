<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Delay Box</strong></h3>
<img src="https://github.com/user-attachments/assets/e461f95a-7478-47f1-8724-adf0e7ffb270" width="400">
<p>The <strong>Delay Box</strong> temporarily stores incoming data and releases it after a specified delay. It is particularly useful for <strong>timing control</strong>, <strong>loop iteration</strong>, and <strong>recursion handling</strong> within <strong>QBlueprint</strong>.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<ul>
<li>
<p>✅ <strong>Delayed Data Transmission</strong></p>
<ul>
<li>
<p>Incoming data is <strong>queued</strong> and released after the defined delay.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Configurable Delay</strong></p>
<ul>
<li>
<p>Delay time can be set dynamically from <strong>another node</strong> via a flow line.</p>
</li>
<li>
<p>Alternatively, the user can <strong>right-click</strong> the delay terminal to set a <strong>default value</strong>.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Internal Queue Management</strong></p>
<ul>
<li>
<p>Each incoming data point is stored in an <strong>internal queue</strong>.</p>
</li>
<li>
<p>Data is released <strong>one by one</strong> at fixed intervals based on the delay value.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Asynchronous Execution</strong></p>
<ul>
<li>
<p>The box operates <strong>asynchronously</strong>, allowing <strong>recursive</strong> and <strong>loop-based</strong> logic without causing <strong>stack overflows</strong>.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Dual Output System</strong></p>
<ul>
<li>
<p><strong>First Output:</strong> The data item being released from the queue.</p>
</li>
<li>
<p><strong>Second Output:</strong> The <strong>current queue size</strong>, updated immediately when new data arrives.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
Data Input | The value that will be sent after a delay.
Delay Input | Defines the time interval before data is released.
Data Output | Sends the delayed data after the specified time.
Queue Size Output | Immediately sends the number of items in the queue when new data arrives.


<hr>
<h3><strong>Example Usage</strong></h3>
<p>🔹 <strong>Example: Button-Triggered Counter with Delay</strong></p>
This example demonstrates how the Delay Box works in a simple scenario:
<ul>
<li>
<p>A Button is connected to a Counter.</p>
</li>
<li>
<p>The Counter sends values to a Delay Box.</p>
</li>
<li>
<p>The Delay Box outputs:</p>
<ul>
      <li><b>First Output:</b> The data item being released from the queue.</li>
      <li><b>Second Output:</b> The <b>current queue size</b>, updated immediately when new data arrives.</li>
    </ul>
</li>
<li>
<p> Both outputs are connected to String Sink boxes to visualize the data.</p>
</li>
</ul>
<img src="https://github.com/user-attachments/assets/9ac658d3-75b3-456a-9f8b-954bd06d77db" width="100%">

<hr>
<h3><strong>Important Notes</strong></h3>
<p>💡 The <strong>queue size output</strong> updates immediately, but <strong>data remains queued</strong> until the delay expires.<br>
💡 The <strong>Delay Box</strong> is an <strong>asynchronous node</strong>, making it useful for recursion and loops.<br>
💡 Prevents <strong>stack overflows</strong> in <strong>deep recursive loops</strong> by controlling execution timing.<br>
💡 <strong>Delay values can be set dynamically</strong> or manually via right-click options.<br>
💡 <strong>You Can Set the delay value to 0</strong> and send the value on the next iteration of the main event loop.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>