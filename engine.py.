from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import urlparse, parse_qs
import json
import re
import urllib.request
import os

class Handler(BaseHTTPRequestHandler):
    def send_json(self, data, status=200):
        body = json.dumps(data, ensure_ascii=False).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
        self.send_header("Access-Control-Allow-Headers", "Content-Type")
        self.end_headers()
        self.wfile.write(body)

    def do_OPTIONS(self):
        self.send_json({"ok": True})

    def do_GET(self):
        parsed = urlparse(self.path)

        if parsed.path == "/api/health":
            return self.send_json({
                "ok": True,
                "engine": "TruePeak Engine",
                "version": "1.0"
            })

        if parsed.path == "/api/youtube/inspect":
            url = parse_qs(parsed.query).get("url", [""])[0]
            match = re.search(
                r"(?:youtu\.be/|youtube\.com/(?:watch\?v=|embed/|shorts/))([A-Za-z0-9_-]{11})",
                url
            )

            if not match:
                return self.send_json({"error": "Invalid YouTube URL"}, 400)

            video_id = match.group(1)
            api_url = "https://www.youtube.com/oembed?url=" + urllib.request.quote(
                "https://www.youtube.com/watch?v=" + video_id, safe=""
            ) + "&format=json"

            try:
                request = urllib.request.Request(
                    api_url,
                    headers={"User-Agent": "TruePeakEngine/1.0"}
                )
                with urllib.request.urlopen(request, timeout=10) as response:
                    info = json.loads(response.read().decode("utf-8"))

                return self.send_json({
                    "ok": True,
                    "title": info.get("title"),
                    "author": info.get("author_name"),
                    "thumbnail": info.get("thumbnail_url"),
                    "video_id": video_id,
                    "analysis_ready": False,
                    "message": "Для анализа кадров нужен разрешённый исходный видеофайл."
                })
            except Exception:
                return self.send_json({"error": "Не удалось получить данные YouTube"}, 502)

        return self.send_json({"error": "Not found"}, 404)

    def log_message(self, format, *args):
        print(format % args)

port = int(os.environ.get("PORT", 8000))
server = HTTPServer(("0.0.0.0", port), Handler)

print("TruePeak Engine 1.0 started on port", port)
server.serve_forever()
