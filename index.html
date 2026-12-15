from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json, datetime, os, threading, requests

TELEGRAM_TOK = os.environ.get('TELEGRAM_TOKEN', '')
if not TELEGRAM_TOK and os.path.exists('/etc/secrets/token.txt'):
    TELEGRAM_TOK = open('/etc/secrets/token.txt').read().strip()
TELEGRAM_UID = os.environ.get('TELEGRAM_CHAT_ID', '')
HOST         = os.environ.get('HOST', '0.0.0.0')
PORT         = int(os.environ.get('PORT', '8000'))


def tg_send(text: str):
    if not TELEGRAM_TOK or not TELEGRAM_UID:
        return
    def _do():
        try:
            r = requests.post(
                f'https://api.telegram.org/bot{TELEGRAM_TOK}/sendMessage',
                json={'chat_id': TELEGRAM_UID, 'text': text, 'parse_mode': 'HTML'},
                timeout=5
            )
            print('TG RESPONSE:', r.status_code, r.text, flush=True)
        except Exception as e:
            print('TG ERROR:', repr(e), flush=True)
    threading.Thread(target=_do, daemon=True).start()


def format_msg(rec: dict) -> str:
    return (
        '📩 <b>Новая заявка</b>\n'
        f'👤 <b>Имя:</b> <code>{rec.get("name","")}</code>\n'
        f'📞 <b>Контакт:</b> <code>{rec.get("contact","")}</code>\n'
        f'💬 <b>Сообщение:</b> <code>{rec.get("message","")}</code>\n'
        f'🕒 {rec.get("recv","")}'
    )


class Collector(BaseHTTPRequestHandler):
    server_version = 'nginx'
    sys_version = ''

    def _cors(self):
        self.send_header('Access-Control-Allow-Origin', '*')
        self.send_header('Access-Control-Allow-Headers', 'Content-Type')
        self.send_header('Access-Control-Allow-Methods', 'POST, OPTIONS')

    def do_OPTIONS(self):
        self.send_response(204); self._cors(); self.end_headers()

    def do_POST(self):
        if self.path != '/api/v1/analytics':
            self.send_response(404); self.end_headers(); return

        try:
            n = int(self.headers.get('Content-Length', 0))
            if n <= 0 or n > 8192:
                raise ValueError('bad length')
            body = self.rfile.read(n)
            rec = json.loads(body.decode('utf-8'))
        except Exception:
            self.send_response(400); self._cors(); self.end_headers(); return

        rec['recv'] = datetime.datetime.now(datetime.timezone.utc).isoformat().replace('+00:00', 'Z')
        rec['ip']   = self.headers.get('X-Forwarded-For', self.client_address[0])

        tg_send(format_msg(rec))
        self.send_response(204); self._cors(); self.end_headers()

    def log_message(self, fmt, *args):
        pass


if __name__ == '__main__':
    print(f'[collector] {HOST}:{PORT} | TG: {"on" if TELEGRAM_TOK else "off"}', flush=True)
    ThreadingHTTPServer((HOST, PORT), Collector).serve_forever()
