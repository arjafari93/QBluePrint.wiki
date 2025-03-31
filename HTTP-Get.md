<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>HTTP GET Box</strong></h3>
<img src="https://github.com/user-attachments/assets/6dba2647-1b45-4769-ba35-d43b0ec0b72d" width="400">
<p>The <strong>HTTP GET Box</strong> allows <strong>sending HTTP GET requests</strong> to retrieve data from a specified <strong>URL</strong> and process the response. It is particularly useful for <strong>fetching real-time data</strong> from APIs.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<ul>
<li>
<p>✅ <strong>Sends HTTP GET requests</strong> to the provided URL.</p>
</li>
<li>
<p>✅ <strong>One Input</strong></p>
<ul>
<li>
<p>The <strong>URL as a string</strong>.</p>
</li>
<li>
<p>If the input is <strong>not a string</strong>, it is <strong>ignored</strong> with no effect.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>One Output</strong></p>
<ul>
<li>
<p>The <strong>HTTP response body as a string</strong>.</p>
</li>
</ul>
</li>
<li>
<p>✅ <strong>Supports Custom Headers</strong></p>
<ul>
<li>
<p>A <strong>settings button</strong> allows users to configure <strong>custom HTTP headers</strong> (key-value pairs).</p>
</li>
<li>
<p>Users can <strong>add</strong> or <strong>remove</strong> headers for additional request customization.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Configuration Options</strong></h3>

Parameter | Description
-- | --
URL Input | The API endpoint or web URL to request.
Custom Headers | Optional key-value pairs for HTTP headers.
Response Output | The received HTTP response body as a string.


<hr>
<h3><strong>Example Usage</strong></h3>
<p>🔹 <strong>Example: Fetching Live Bitcoin Price from Coinbase API</strong><br>
1️⃣ The <strong>HTTP GET Box</strong> sends a request to:</p>
<pre><code>https://api.coinbase.com/v2/prices/BTC-USD/spot
</code></pre>
<p>2️⃣ The <strong>response JSON</strong> is received:</p>
<pre><code class="language-json">{"data":{"amount":"65000.50"}}
</code></pre>
<p>3️⃣ The <strong>first JSON Box</strong> extracts the <code inline="">"data"</code> key:</p>
<pre><code class="language-json">{"amount":"65000.50"}
</code></pre>
<p>4️⃣ The <strong>second JSON Box</strong> extracts the <code inline="">"amount"</code> key:</p>
<pre><code>"65000.50"
</code></pre>
<p>5️⃣ The <strong>final value is displayed</strong> in a UI element like a label.</p>
<hr>
<h3><strong>Example Diagram</strong></h3>
<img src="https://github.com/user-attachments/assets/87f4cc75-2157-480a-a738-7f8affd9dc10" width="100%">
<p>📡 <strong>HTTP GET Box</strong> → 🔄 <strong>JSON Box 1</strong> → 🎯 <strong>JSON Box 2</strong> → 📊 <strong>Displayed Price</strong></p>
<hr>
<h3><strong>Important Notes</strong></h3>
<p>💡 <strong>URL input must be a string</strong>; otherwise, the request is ignored.<br>
💡 <strong>Response output is always a string</strong>, requiring JSON parsing if necessary.<br>
💡 <strong>Custom headers can be added</strong> via the settings button for API authentication or other needs.<br>
💡 <strong>Can be used for real-time data fetching</strong>, such as cryptocurrency prices, weather updates, or stock market data.</p>
<hr>
<img src="https://github.com/user-attachments/assets/89b24499-8fdf-49cb-8ff5-59383e5973a9" width="400">

</body></html><!--EndFragment-->
</body>
</html>