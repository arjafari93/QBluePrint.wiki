<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Button</strong></h3>

<img src="https://github.com/user-attachments/assets/94fb441b-6ac4-455f-bd7c-e8a6d6ba6495" width="400">
<p>The <strong>Button</strong> node is an interactive element that allows users to send a value when clicked. The value can be dynamically set by connecting the input terminal to other nodes or manually entered by right-clicking the input terminal and specifying the value and type.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<p>✅ Has an <strong>input terminal</strong> that determines the value to be sent.<br>
✅ Supports all data types.<br>
✅ Allows <strong>dynamic value setting</strong> by connecting to other nodes.<br>
✅ Users can <strong>manually enter</strong> a value and type by right-clicking the input terminal.<br>
✅ When clicked, the <strong>current input value is sent</strong> to the connected nodes.</p>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
Input Terminal | Defines the value to be sent on click (can be connected to another node or set manually).
Manual Input | Right-click to enter a value and select its type manually.
Click Action | Sends the current value when clicked.


<hr>
<h3><strong>Example Usage</strong></h3>
<h4><strong>Scenario: Manually Triggering a Value</strong></h4>
<p>🔹 <strong>Manual Input</strong>: Right-click the input terminal, enter <code inline="">"Hello"</code> as a <strong>string</strong>, and set it.<br>
🔹 Click the <strong>Button</strong>, and <code inline="">"Hello"</code> is sent to connected nodes.</p>
<h4><strong>Scenario: Dynamically Updating the Value</strong></h4>
<p>🔹 Connect the input terminal to a <strong>Variable Node</strong> storing an integer.<br>
🔹 The button will always send the latest value of that variable when clicked.</p>
<hr>
<h3><strong>Example Diagram</strong></h3>
<pre><code>[Variable Node] → [Button] → [Display Node]
</code></pre>
<ul>
<li>
<p>The <strong>Variable Node</strong> updates the value dynamically.</p>
</li>
<li>
<p>The <strong>Button</strong> sends the value when clicked.</p>
</li>
<li>
<p>The <strong>Display Node</strong> receives and processes the value.</p>
</li>
</ul>
<hr>
<h3><strong>Notes</strong></h3>
<p>
💡 Works well with <strong>Variable Nodes</strong> for dynamic updates.<br>
💡 Right-clicking on the input terminal allows manual value entry.</p>
</body></html><!--EndFragment-->
</body>
</html>