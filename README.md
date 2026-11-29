# register-lab

## ติดตั้ง

```bash
pip install -r requirements.txt
playwright install chromium
```

## ยืนยันที่จะทดสอบก่อน แล้วเริ่มรันทั้งหมด

```bash
docker compose up -d --wait
pytest
```