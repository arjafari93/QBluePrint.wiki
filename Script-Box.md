<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Script Box</strong></h3>
<img src="https://github.com/user-attachments/assets/4caa67ed-b938-4c45-88b4-a8694cf6ba52" width="400">
<p>The <strong>Script Box</strong> allows users to execute custom JavaScript functions within the blueprint system. It is useful for implementing custom logic, processing multiple inputs, and generating dynamic outputs.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<ul>
<li>
<p>✅ <strong>User-Defined JavaScript Function</strong></p>
<ul>
<li>
<p>Users write a JavaScript function that processes input values.</p>
</li>
<li>
<p>The function <strong>must be named</strong> <code inline="">functionBlock</code>, as the backend searches for this specific name.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Dynamic Input Handling</strong></p>
<ul>
<li>
<p>Accepts multiple inputs, all treated as <strong>strings</strong> internally.</p>
</li>
<li>
<p>Users must <strong>convert values inside the script</strong> to the appropriate type if needed.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Flexible Output Generation</strong></p>
<ul>
<li>
<p>The function <strong>must return an array</strong> containing values for each output terminal.</p>
</li>
<li>
<p>All outputs are sent as <strong>strings</strong>, so additional conversion may be needed outside the Script Box.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Configurable Number of Inputs &amp; Outputs</strong></p>
<ul>
<li>
<p><strong>Inputs and outputs can be configured</strong> via the <strong>settings button</strong> and corresponding popup window.</p>
</li>
<li>
<p>Changing these values dynamically updates the terminals.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
Number of Inputs | Set through the settings button; dynamically updates input terminals.
Number of Outputs | Set through the settings button; dynamically updates output terminals.
JavaScript Function | The user-defined function that processes inputs and generates outputs.
Error Message | Displays syntax errors or incorrect function behavior.


<hr>
<h3><strong>Example Usage</strong></h3>
<img src="https://github.com/user-attachments/assets/247cc497-e7ac-4f01-86c8-5455da757573" width="100%">
<img src="https://github.com/user-attachments/assets/9da3155c-a6b8-413d-958a-e36f5013ea5f" width="400">
<p>🔹 <strong>Example 1: Mathematical Operations</strong></p>
<pre><code class="language-js">function functionBlock(in0, in1, in2) {
    var addition = parseInt(in0) + parseFloat(in1);
    var diff = parseInt(in1) - parseFloat(in2);
    var appendedVal = in2 + " Value";
    return [in0, addition, diff, appendedVal, "custom value"];
}
</code></pre>
<h4><strong>Explanation:</strong></h4>
<ul>
<li>
<p><strong>Inputs:</strong></p>
<ul>
<li>
<p><code inline="">in0</code>: Integer</p>
</li>
<li>
<p><code inline="">in1</code>: Floating-point number</p>
</li>
<li>
<p><code inline="">in2</code>: Integer</p>
</li>
</ul>
</li>
<li>
<p><strong>Processing:</strong></p>
<ul>
<li>
<p>Adds <code inline="">in0</code> and <code inline="">in1</code></p>
</li>
<li>
<p>Subtracts <code inline="">in2</code> from <code inline="">in1</code></p>
</li>
<li>
<p>Appends <code inline="">"Value"</code> to <code inline="">in2</code></p>
</li>
<li>
<p>Returns array of values</p>
</li>
</ul>
</li>
<li>
<p><strong>Outputs:</strong></p>
<ul>
<li>
<p>Output 0 → <code inline="">in0</code> (original value)</p>
</li>
<li>
<p>Output 1 → <code inline="">addition</code></p>
</li>
<li>
<p>Output 2 → <code inline="">diff</code></p>
</li>
<li>
<p>Output 3 → <code inline="">appendedVal</code></p>
</li>
<li>
<p>Output 4 → <code inline="">"custom value"</code></p>
</li>
</ul>
</li>
</ul>
<p>🔹 <strong>Example 2: String Manipulation</strong></p>
<pre><code class="language-js">function functionBlock(input) {
    return [input.toUpperCase(), input.length];
}
</code></pre>
<h4><strong>Explanation:</strong></h4>
<ul>
<li>
<p>Converts the input string to uppercase and returns its length.</p>
</li>
</ul>
<hr>
<h3><strong>Example Diagram</strong></h3>
<img src="https://github.com/user-attachments/assets/868c1589-d264-46f7-acf2-cdcd0ffb9c08" width="100%">
<ul>
<li>
<p><strong>Timers connected</strong> to input terminals.</p>
</li>
<li>
<p><strong>Script processes</strong> the input data.</p>
</li>
<li>
<p><strong>String Sink displays</strong> the processed outputs.</p>
</li>
</ul>
<hr>
<h3><strong>Important Notes</strong></h3>
<p>💡 The function <strong>must be named <code inline="">functionBlock</code></strong> for the script to work.<br>
💡 Inputs are treated as <strong>strings</strong>, so type conversion must be handled <strong>inside</strong> the script.<br>
💡 Outputs are also <strong>strings</strong>, so additional conversion may be needed outside the Script Box.<br>
💡 Use the <strong>settings button</strong> to configure the number of inputs and outputs dynamically.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>