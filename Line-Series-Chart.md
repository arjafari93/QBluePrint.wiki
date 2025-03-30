<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h3><strong>Line Series Chart</strong></h3>
<img src="https://github.com/user-attachments/assets/51b41419-a82b-4728-9fe6-61e460ed0618" width="400">
<p>The <strong>Line Series Chart</strong> node is used to visualize numerical data dynamically as a line graph. It accepts various input types and attempts to convert them into numerical values for plotting.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<ul>
<li>
<p>✅ <strong>Inputs</strong>:</p>
<ul>
<li>
<p><strong>Input</strong>: Accepts values of any type (including strings) and converts them to <strong>double</strong> internally for plotting.</p>
</li>
<li>
<p><strong>Reset</strong>: Clears the chart when receiving a <strong>true</strong> value.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Dynamic Data Handling</strong>:</p>
<ul>
<li>
<p>The chart appends new values until it reaches the <strong>maximum number of points</strong>.</p>
</li>
<li>
<p>When the list model contains more data than the maximum limit, the <strong>oldest data is removed</strong> and the chart scrolls.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Configurable Settings</strong>:</p>
<ul>
<li>
<p>A <strong>settings icon</strong> at the top right allows users to adjust the <strong>maximum number of displayed points</strong>.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Output Value</strong>:</p>
<ul>
<li>
<p>Outputs the <strong>current number of displayed points</strong> in the chart.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>On-Box Display</strong>:</p>
<ul>
<li>
<p>Shows the <strong>latest received value</strong> and the <strong>current point count</strong> directly on the chart box.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
Input | Accepts values (any type) and converts them to double for plotting.
Reset | Clears the chart when receiving a true signal.
Max Display Points | Defines the maximum number of points shown before the chart starts shifting.
Output | The number of currently displayed points in the chart.


<hr>
<h3><strong>Example Usage</strong></h3>
<h4><strong>Scenario: Real-Time Sensor Data Visualization</strong></h4>
<p>🔹 A <strong>sensor node</strong> sends periodic temperature readings (e.g., <code inline="">"23.5"</code> as a string).<br>
🔹 The <strong>Line Series Chart</strong> converts it to <code inline="">double</code> and plots it.<br>
🔹 When the data count exceeds the max limit, the <strong>oldest points are removed</strong> to maintain a rolling effect.<br>
🔹 Sending True on <strong>reset input</strong> clears all data from the chart.</p>
<hr>
<h3><strong>Example Diagram</strong></h3>
<pre><code>[Sensor Node] → [Line Series Chart]
[Button] → [Reset Input of Chart]
</code></pre>
<ul>
<li>
<p><strong>Sensor Node</strong> sends values to the chart.</p>
</li>
<li>
<p><strong>Button Node</strong> clears the chart when clicked.</p>
</li>
</ul>

<img src="https://github.com/user-attachments/assets/ffa7db13-b96b-4c2a-9bba-124ad7efd39b" width="100%">
<hr>
<h3><strong>Notes</strong></h3>
<p>💡 The chart <strong>automatically converts</strong> all inputs to <code inline="">Numeric Values</code>. Non-convertible values will be probably displayed as 0.<br>
💡 The <strong>max number of display points</strong> can be adjusted via the <strong>settings icon</strong>.<br>
💡 The <strong>output terminal</strong> provides the count of currently plotted points.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>