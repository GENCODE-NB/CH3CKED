# Garena SSO Checker

เครื่องมือตรวจสอบบัญชี Garena (ใช้กับ **บัญชีของคุณเองเท่านั้น**)  
ตรวจว่า username:password ยังล็อกอินได้หรือไม่ → ส่งออกผลลัพธ์เป็น CSV  

---

## วิธีใช้งาน

### 1) ติดตั้ง
```bash
python -m venv venv
.\venv\Scripts\activate    # Windows
# หรือ source venv/bin/activate (Mac/Linux)

pip install -r requirements.txt
python -m playwright install chromium