[Single file print headers](#single-file-print-headers)  


## Single file print headers
```python
#!/usr/bin/env python3
"""
Simple Flask app to display all request headers
"""

from flask import Flask, request, jsonify, render_template_string
import datetime

app = Flask(__name__)

# HTML template for browser display
HTML_TEMPLATE = """
<!DOCTYPE html>
<html>
<head>
    <title>Request Headers Display</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        .header { background: #f5f5f5; padding: 10px; margin: 5px 0; border-left: 4px solid #007cba; }
        .timestamp { color: #666; font-size: 0.9em; }
        .json-btn { background: #007cba; color: white; padding: 10px 15px; text-decoration: none; border-radius: 4px; }
    </style>
</head>
<body>
    <h1>Request Headers</h1>
    <p class="timestamp">Generated at: {{ timestamp }}</p>
    
    <p><a href="/json" class="json-btn">View as JSON</a></p>
    
    <h2>All Headers Received:</h2>
    {% for key, value in headers.items() %}
        <div class="header">
            <strong>{{ key }}</strong>: {{ value }}
        </div>
    {% endfor %}
    
    <h2>Request Information:</h2>
    <div class="header">
        <strong>Client IP</strong>: {{ client_ip }}
    </div>
    <div class="header">
        <strong>User Agent</strong>: {{ user_agent }}
    </div>
    <div class="header">
        <strong>Method</strong>: {{ method }}
    </div>
    <div class="header">
        <strong>URL</strong>: {{ url }}
    </div>
</body>
</html>
"""

@app.route('/')
def show_headers():
    """Display all headers in a formatted HTML page"""
    headers_dict = dict(request.headers)
    
    context = {
        'timestamp': datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S'),
        'headers': headers_dict,
        'client_ip': request.remote_addr,
        'user_agent': request.headers.get('User-Agent', 'Not specified'),
        'method': request.method,
        'url': request.url
    }
    
    return render_template_string(HTML_TEMPLATE, **context)

@app.route('/json')
def show_headers_json():
    """Return all headers as JSON"""
    headers_dict = dict(request.headers)
    
    response_data = {
        'timestamp': datetime.datetime.now().isoformat(),
        'headers': headers_dict,
        'client_info': {
            'ip_address': request.remote_addr,
            'user_agent': request.headers.get('User-Agent'),
            'method': request.method,
            'url': request.url,
            'scheme': request.scheme
        }
    }
    
    return jsonify(response_data)

@app.route('/plain')
def show_headers_plain():
    """Return all headers as plain text"""
    output = []
    output.append(f"Timestamp: {datetime.datetime.now().isoformat()}")
    output.append(f"Client IP: {request.remote_addr}")
    output.append(f"Method: {request.method}")
    output.append(f"URL: {request.url}")
    output.append("")
    output.append("HEADERS:")
    output.append("=" * 50)
    
    for key, value in request.headers:
        output.append(f"{key}: {value}")
    
    return '\n'.join(output), 200, {'Content-Type': 'text/plain; charset=utf-8'}

@app.route('/health')
def health_check():
    """Simple health check endpoint"""
    return jsonify({
        'status': 'healthy',
        'timestamp': datetime.datetime.now().isoformat(),
        'service': 'Headers Display App'
    })

if __name__ == '__main__':
    print("Starting Flask Headers Display App...")
    print("Available endpoints:")
    print("  http://localhost:5000/       - HTML display")
    print("  http://localhost:5000/json   - JSON format") 
    print("  http://localhost:5000/plain  - Plain text")
    print("  http://localhost:5000/health - Health check")
    print("\nPress Ctrl+C to stop the server")
    
    # Run the app
    app.run(
        host='0.0.0.0', 
        port=5000, 
        debug=True
    )
```

---

