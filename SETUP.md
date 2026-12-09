# เครื่องมือช่วยแต่งโคลงสี่สุภาพ — ตั้งค่า Firebase
1. Firebase Console → สร้างโปรเจกต์ใหม่ → Build > Firestore Database > Create (production)
2. Project settings > Your apps > Web (</>) → คัดลอก firebaseConfig ไปใส่ใน index.html (บล็อก `const firebaseConfig`)
3. Firestore > Rules → วางเนื้อหาจาก firestore.rules แล้ว Publish
4. อัปขึ้น GitHub Pages พร้อมโฟลเดอร์ fonts/
ถ้ายังไม่ใส่ config เว็บยังแต่งและตรวจโคลงได้ตามปกติ (โหมดห้องเรียน/ซิงก์ Cloud จะยังไม่ทำงาน)
