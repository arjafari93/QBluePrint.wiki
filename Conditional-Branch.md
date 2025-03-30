<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Conditional Branch</strong></h3>
<img src="https://github.com/user-attachments/assets/e0f195f6-fffc-4ed7-a884-af9ef61d2d52" width="400">
<p>The <strong>Conditional Branch</strong> node is used to direct input data to one of two outputs based on a boolean condition. It acts as a decision-making node, routing data dynamically based on logical conditions.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<ul>
<li>
<p>✅ <strong>Two Inputs</strong>:</p>
<ul>
<li>
<p><strong>Data</strong>: The value that will be forwarded to one of the outputs. Can be of any type.</p>
</li>
<li>
<p><strong>Condition</strong>: Determines which output the data will be sent to. Converted to <strong>bool</strong> internally.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Two Outputs</strong>:</p>
<ul>
<li>
<p><strong>True</strong>: Data is sent here if the condition evaluates to <strong>true</strong>.</p>
</li>
<li>
<p><strong>False</strong>: Data is sent here if the condition evaluates to <strong>false</strong>.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Automatic Type Handling</strong>:</p>
<ul>
<li>
<p>The <strong>Condition</strong> input is converted into <strong>bool</strong> internally, regardless of the original type.</p>
</li>
<li>
<p>The <strong>Data</strong> input remains unchanged and is forwarded to the correct output.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
Data | The input value to be routed based on the condition.
Condition | Evaluated as a boolean. Determines which output is used.
True Output | Receives Data when Condition is true.
False Output | Receives Data when Condition is false.


<hr>
<h3><strong>Example Usage</strong></h3>
<h4><strong>Scenario: Conditional Data Routing to Charts</strong></h4>
<p>🔹 A <strong>Timer</strong> sends a value to the <strong>Condition</strong> input at regular intervals.<br>
🔹 A <strong>Boolean Generator</strong> provides a condition (true/false).<br>
🔹 An <strong>Integer Source</strong> sends numerical data to the <strong>Data</strong> input.<br>
🔹 When the condition is <strong>true</strong>, the integer value is sent to <strong>Line Series Chart 1</strong>.<br>
🔹 When the condition is <strong>false</strong>, the integer value is sent to <strong>Line Series Chart 2</strong>.</p>
<hr>
<h3><strong>Example Diagram</strong></h3>
<p><img src="https://github.com/user-attachments/assets/13780d8c-37d2-45ef-b6d8-8dab547b6c1c"  width="100%"></p>
<ul>
<li>
<p><strong>Timer</strong> → Sends a value to <strong>Condition</strong> (boolean).</p>
</li>
<li>
<p><strong>Integer Source</strong> → Sends values to <strong>Data</strong> input.</p>
</li>
<li>
<p><strong>Conditional Branch</strong> → Routes data based on <strong>Condition</strong>.</p>
</li>
<li>
<p><strong>True Output</strong> → Connected to <strong>Line Series Chart 1</strong>.</p>
</li>
<li>
<p><strong>False Output</strong> → Connected to <strong>Line Series Chart 2</strong>.</p>
</li>
</ul>
<hr>
<h3><strong>Notes</strong></h3>
<p>💡 <strong>Condition</strong> input is always converted to <strong>bool</strong>.<br>
💡 <strong>Data</strong> remains unchanged and is directed to either output.<br>
💡 Useful for dynamically filtering or routing values based on logic.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>