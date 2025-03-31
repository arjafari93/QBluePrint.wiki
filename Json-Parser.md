<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>JSON Box</strong></h3>
<img src="https://github.com/user-attachments/assets/807fe1c4-9923-45fc-861f-c9577ca48bd2" width="400">
<p>The <strong>JSON Box</strong> is used to <strong>parse JSON strings</strong> and extract specific values based on a provided key. It is ideal for <strong>handling structured data</strong> in QBlueprint, allowing seamless <strong>data extraction</strong> from complex JSON objects.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<ul>
<li>
<p>✅ <strong>Extracts Values from JSON Strings</strong></p>
<ul>
<li>
<p>Takes a <strong>JSON-formatted string</strong> and retrieves the value for a specified key.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Two Inputs</strong></p>
<ul>
<li>
<p><strong>JSON Input:</strong> The string representation of the JSON data.</p>
</li>
<li>
<p><strong>Key Input:</strong> The key whose value needs to be extracted.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>One Output</strong></p>
<ul>
<li>
<p>Always returns the extracted <strong>value as a string</strong>.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Strict JSON Input Requirement</strong></p>
<ul>
<li>
<p>The <strong>JSON input must be a string</strong>; otherwise, it is <strong>discarded</strong> with no effect.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Flexible Key Input</strong></p>
<ul>
<li>
<p>The key can be <strong>any type</strong>, but it will always be <strong>converted to a string</strong> before processing.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
JSON Input | A string containing JSON-formatted data.
Key Input | The key whose value needs to be extracted.
Value Output | The extracted value, always returned as a string.


<hr>
<h3><strong>Example Usage</strong></h3>
<p>🔹 <strong>Example 1: Extracting Nested JSON Values</strong></p>
<ul>
<li>
<p>A <strong>timer node</strong> generates the following JSON string:</p>
<pre><code class="language-json">{"data":{"amount":"82551.935"}}
</code></pre>
</li>
<li>
<p>The <strong>first JSON Box</strong> extracts the <code inline="">"data"</code> key, producing:</p>
<pre><code class="language-json">{"amount":"82551.935"}
</code></pre>
</li>
<li>
<p>The <strong>second JSON Box</strong> extracts the <code inline="">"amount"</code> key, producing:</p>
<pre><code>82551.935
</code></pre>
</li>
<li>
<p>The final result is <strong>always a string</strong>, so conversion might be needed <strong>outside</strong> the JSON Box.</p>
</li>
</ul>
<hr>
<h3><strong>Example Diagram</strong></h3>
<p><img src="https://github.com/user-attachments/assets/6374c3ef-fe50-4576-a1c9-538792ad7668" width="100%"></p>
<p>1️⃣ <strong>Timer Node</strong> → Sends JSON string to <strong>JSON Box 1</strong><br>
2️⃣ <strong>JSON Box 1</strong> → Extracts <code inline="">"data"</code> key → Outputs <code inline="">{"amount":"82551.935"}</code><br>
3️⃣ <strong>JSON Box 2</strong> → Extracts <code inline="">"amount"</code> key → Outputs <code inline="">"82551.935"</code></p>
<hr>
<h3><strong>Important Notes</strong></h3>
<p>💡 <strong>JSON input must be a string</strong>; otherwise, the data is <strong>ignored</strong>.<br>
💡 <strong>Key input is converted to a string</strong> before extraction.<br>
💡 <strong>Output is always a string</strong>, so <strong>additional conversion</strong> might be needed.<br>
💡 <strong>Supports nested JSON extraction</strong> by chaining multiple JSON Boxes.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>