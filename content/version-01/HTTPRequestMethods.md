 ---
date: 2026-12-28T09:00:00+07:00
title: "HTTP Request Methods"
group: "HTTP"
sorts: 156
terms: "markup"
owner: "nayla-farah-nursetyowati" 
description: "Fungsi method HTTP beserta contoh server dan client sederhana"
---

## General
HTTP mengatur komunikasi antara client dan server. Setiap request membawa sebuah *method* yang menyatakan tindakan yang diminta, misalnya membaca, menambah, mengubah, atau menghapus data.

## Attribute

| Method | Fungsi | Safe | Idempotent |
|---|---|---|---|
| GET | Mengambil data | Ya | Ya |
| POST | Mengirim data baru | Tidak | Tidak |
| PUT | Mengganti data | Tidak | Ya |
| PATCH | Mengubah sebagian data | Tidak | Tidak dijamin |
| DELETE | Menghapus data | Tidak | Ya |
| HEAD | Mengambil header saja | Ya | Ya |
| OPTIONS | Menanyakan method yang diizinkan | Ya | Ya |

*Safe* berarti tidak dimaksudkan mengubah data. *Idempotent* berarti request yang diulang memberi efek yang sama di server.

## Example

Jalankan server berikut (`python3 server.py`), lalu kirim request secara berurutan dari terminal lain. Output berasal dari eksekusi sebenarnya; header `Server` dan `Date` dihilangkan.

```python
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

data = {1: {"nama": "Budi", "umur": 20}}

class Handler(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def kirim(self, status, isi=None, header=None):
        body = b"" if isi is None else json.dumps(isi).encode()
        self.send_response(status)
        for k, v in (header or {}).items():
            self.send_header(k, v)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        if self.command != "HEAD":
            self.wfile.write(body)

    def baca(self):
        return json.loads(self.rfile.read(int(self.headers["Content-Length"])))

    def id(self):
        return int(self.path.rsplit("/", 1)[1])

    def do_GET(self):
        item = data.get(self.id())
        self.kirim(200, item) if item else self.kirim(404, {"error": "tidak ada"})

    do_HEAD = do_GET

    def do_POST(self):
        baru = max(data, default=0) + 1
        data[baru] = self.baca()
        self.kirim(201, data[baru], {"Location": f"/users/{baru}"})

    def do_PUT(self):
        data[self.id()] = self.baca()
        self.kirim(200, data[self.id()])

    def do_PATCH(self):
        data[self.id()].update(self.baca())
        self.kirim(200, data[self.id()])

    def do_DELETE(self):
        data.pop(self.id(), None)
        self.kirim(204)

    def do_OPTIONS(self):
        self.kirim(204, header={"Allow": "GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS"})

ThreadingHTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

### code snippet 1
GET: membaca data

```bash
curl -i http://127.0.0.1:8000/users/1
```

```http
HTTP/1.0 200 OK
Content-Length: 28

{"nama": "Budi", "umur": 20}
```

### code snippet 2
POST: membuat data baru

```bash
curl -i -X POST http://127.0.0.1:8000/users -d '{"nama":"Sari","umur":22}'
```

```http
HTTP/1.0 201 Created
Location: /users/2
Content-Length: 28

{"nama": "Sari", "umur": 22}
```

### code snippet 3
PUT: mengganti seluruh data

```bash
curl -i -X PUT http://127.0.0.1:8000/users/2 -d '{"nama":"Sari Dewi"}'
```

```http
HTTP/1.0 200 OK
Content-Length: 21

{"nama": "Sari Dewi"}

# "umur" hilang karena seluruh data diganti
```

### code snippet 4
PATCH: mengubah sebagian data

```bash
curl -i -X PATCH http://127.0.0.1:8000/users/1 -d '{"umur":21}'
```

```http
HTTP/1.0 200 OK
Content-Length: 28

{"nama": "Budi", "umur": 21}
```

### code snippet 5
HEAD: hanya header

```bash
curl -I http://127.0.0.1:8000/users/1
```

```http
HTTP/1.0 200 OK
Content-Length: 28
```

### code snippet 6
OPTIONS: method yang diizinkan

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/users
```

```http
HTTP/1.0 204 No Content
Allow: GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS
Content-Length: 0
```

### code snippet 7
DELETE: menghapus data

```bash
curl -i -X DELETE http://127.0.0.1:8000/users/2
curl -i http://127.0.0.1:8000/users/2
```

```http
HTTP/1.0 204 No Content
Content-Length: 0

HTTP/1.0 404 Not Found
Content-Length: 22

{"error": "tidak ada"}
```

## Security and Privacy
- Jangan kirim data sensitif lewat URL GET karena dapat tersimpan di riwayat dan log server.
- POST tidak otomatis aman. Gunakan HTTPS untuk mengenkripsi data.
- Terapkan autentikasi dan otorisasi pada method yang mengubah data, serta lindungi form berbasis cookie dari CSRF.
- Server contoh ini hanya untuk belajar: tanpa validasi input dan autentikasi.

## Technical Summary
- GET dapat di-cache dan di-bookmark. Panjang URL dibatasi oleh browser dan server.
- Response POST umumnya tidak di-cache, meskipun standar membolehkannya pada kondisi tertentu.
- HTTP tidak menetapkan batas ukuran body, tetapi server biasanya membatasinya.
- Status yang muncul di contoh: 200 OK, 201 Created, 204 No Content, 404 Not Found.

## Spesifications

| Dokumen | Isi |
|---|---|
| RFC 9110 | Semantik HTTP dan method |
| RFC 9111 | Caching HTTP |
| RFC 5789 | Method PATCH |

## Compability

| Method | Form HTML | `fetch` JavaScript | curl |
|---|---|---|---|
| GET, POST | Didukung | Didukung | Didukung |
| PUT, PATCH, DELETE | Tidak didukung | Didukung | Didukung |
| HEAD, OPTIONS | Tidak didukung | Didukung | Didukung |

Request lintas origin dari browser juga mengikuti aturan CORS.

## Reference

- Dusseault, L., & Snell, J. (2010). *PATCH method for HTTP* (RFC 5789). RFC Editor. https://www.rfc-editor.org/rfc/rfc5789
- Fielding, R., Nottingham, M., & Reschke, J. (2022a). *HTTP semantics* (RFC 9110). RFC Editor. https://www.rfc-editor.org/rfc/rfc9110
- Fielding, R., Nottingham, M., & Reschke, J. (2022b). *HTTP caching* (RFC 9111). RFC Editor. https://www.rfc-editor.org/rfc/rfc9111
- W3Schools. (n.d.). *HTTP request methods*. https://www.w3schools.com/tags/ref_httpmethods.asp
