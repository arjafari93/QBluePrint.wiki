<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Counter</strong></h3>

<img src="https://github.com/user-attachments/assets/5073c93a-da89-4158-9f90-faa95ca7672b" width="400">
<p>The <strong>Counter</strong> node is used to increment or decrement a value in a sequence, based on user-defined initialization and step values. It is perfect for creating loops and counting elements in a sequence.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<ul>
<li>
<p>✅ <strong>Three inputs</strong>:</p>
<ul>
<li>
<p><strong>++</strong>: Triggers the counter to increment or decrement by the defined step value. The exact value of the input is ignored.</p>
</li>
<li>
<p><strong>Init</strong>: Sets the initial value from which the counter will start. Interpreted as an <strong>int</strong>. Changing the Init value will reset the counter.</p>
</li>
<li>
<p><strong>Step</strong>: Defines the value by which the counter increases or decreases. Interpreted as an <strong>int</strong>. The step can be negative, allowing the counter to go backward.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Data Conversion</strong>:</p>
<ul>
<li>
<p>The <strong>Init</strong> and <strong>Step</strong> inputs can accept strings, but they will be <strong>converted</strong> to integers for proper interpretation.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Output Value</strong>:</p>
<ul>
<li>
<p>The output is always an <strong>int</strong>, regardless of the input type.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Ideal for Loops</strong>:</p>
<ul>
<li>
<p>Perfect for creating loops or counting elements in a sequence.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
++ | Triggers the counter to increment or decrement based on the Step value.
Init | Sets the initial counter value, interpreted as an int.
Step | Defines the step size for incrementing or decrementing, interpreted as an int. Can be negative.
Output | Always outputs the current counter value as an int.


<hr>
<h3><strong>Example Usage</strong></h3>
<h4><strong>Scenario: Counting Items in a Loop</strong></h4>
<p>🔹 A <strong>counter node</strong> is initialized with a value of <code inline="">0</code> and a step of <code inline="">1</code>.<br>
🔹 Each time the <strong>++ input</strong> is triggered, the counter <strong>increases</strong> by <code inline="">1</code>.<br>
🔹 If the <strong>Step</strong> value is set to <code inline="">-1</code>, the counter <strong>decreases</strong> when triggered.<br>
🔹 The output will always be an <strong>integer</strong> representing the current count.</p>
<hr>
<h3><strong>Example Diagram</strong></h3>
<pre><code>[Trigger] → [Counter]
             |  ↑
             |  |
        [Init] [Step]
</code></pre>
<ul>
<li>
<p><strong>Trigger</strong>: Triggers the increment/decrement when activated.</p>
</li>
<li>
<p><strong>Init</strong>: Sets the starting point of the counter.</p>
</li>
<li>
<p><strong>Step</strong>: Defines the increment/decrement value.</p>
</li>
</ul>
<hr>
<h3><strong>Notes</strong></h3>
<p>💡 The <strong>Init</strong> and <strong>Step</strong> inputs can accept <strong>strings</strong> (e.g., <code inline="">"5"</code>) but will be <strong>converted to int</strong> for correct functionality.<br>
💡 The <strong>output</strong> is always an <strong>int</strong>, regardless of the input types.<br>
💡 This node is ideal for creating loops or counting occurrences within a process.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>