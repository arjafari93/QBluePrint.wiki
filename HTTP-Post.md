<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>HTTP POST Box</strong></h3>
<img src="https://github.com/user-attachments/assets/cd7c9f4a-51bd-4ec9-86e8-8e5a03c24d7a" width="400">
<p>The <strong>HTTP POST Box</strong> allows <strong>sending HTTP POST requests</strong> to a specified <strong>URL</strong> with a <strong>data payload</strong> and processes the response. It is useful for <strong>sending data to web services or APIs</strong>.</p>
<hr>
<h3><strong>Functionality</strong></h3>
<ul>
<li>
<p>✅ <strong>Sends HTTP POST requests</strong> to the provided URL with data.</p>
</li>
<li>
<p>✅ <strong>Two Inputs</strong></p>
<ul>
<li>
<p><strong>URL (String)</strong> → The API endpoint to send the request.</p>
</li>
<li>
<p><strong>Data (String)</strong> → The payload sent in the POST request.</p>
</li>
<li>
<p>If either input is <strong>not a string</strong>, it is <strong>ignored</strong> with no effect.</p>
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
URL Input | The API endpoint or web URL to send the request.
Data Input | The content to be posted (converted to a string).
Custom Headers | Optional key-value pairs for HTTP headers.
Response Output | The received HTTP response body as a string.


<hr>
<h3><strong>Example Usage</strong></h3>
<p>🔹 <strong>Example: Sending Data to an API</strong><br>
1️⃣ The <strong>HTTP POST Box</strong> sends a request to:</p>
<pre><code>https://httpbin.org/post
</code></pre>
<p>2️⃣ The <strong>data payload</strong> sent:</p>
<pre><code>"test 1234"
</code></pre>
<p>3️⃣ The <strong>response JSON</strong> is received:</p>
<pre><code class="language-json">
{
  "args": {}, 
  "data": "", 
  "files": {}, 
  "form": {
    "test 1234": ""
  }, 
  "headers": {
    "Accept-Encoding": "gzip, deflate", 
    "Accept-Language": "en-US,*", 
    "Content-Length": "9", 
    "Content-Type": "application/x-www-form-urlencoded", 
    "Host": "httpbin.org", 
    "User-Agent": "Mozilla/5.0", 
    "X-Amzn-Trace-Id": "Root=1-67eb1748-42685078590783f90788e80f"
  }, 
  "json": null, 
  "origin": "173.244.56.6", 
  "url": "https://httpbin.org/post"
}

</code></pre>
<p>4️⃣ The <strong>JSON Box</strong> extracts the <code inline="">"origin"</code> key:</p>
<pre><code>"173.244.56.6"
</code></pre>
<p>5️⃣ The <strong>final value is displayed</strong> in a UI element like a label.</p>
<hr>
<h3><strong>Example Diagram</strong></h3>
<img src="https://github.com/user-attachments/assets/a331d26b-54c5-49ca-b676-f7630b567500" width="100%">
<p>📡 <strong>HTTP POST Box</strong> → 🔄 <strong>JSON Box</strong> → 📊 <strong>Displayed Response</strong></p>
<hr>
<h3><strong>Important Notes</strong></h3>
<p>💡 <strong>Both URL and data inputs must be strings</strong>; otherwise, the request is ignored.<br>
💡 <strong>Response output is always a string</strong>, requiring JSON parsing if necessary.<br>
💡 <strong>Custom headers can be added</strong> via the settings button for API authentication or other needs.<br>
💡 <strong>Useful for sending data to web servers</strong>, such as form submissions, logging, or cloud integrations.</p>
<hr>
<img src="https://github.com/user-attachments/assets/c0c33a0b-dbf1-4e45-ad89-bdc88a6c9b93" width="400">
</body></html><!--EndFragment-->
</body>
</html>