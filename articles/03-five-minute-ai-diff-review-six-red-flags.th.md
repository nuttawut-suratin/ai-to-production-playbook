[English](./03-five-minute-ai-diff-review-six-red-flags.md) | [ภาษาไทย](./03-five-minute-ai-diff-review-six-red-flags.th.md)

# ตรวจโค้ด AI ใน 5 นาที: 6 จุดอันตรายที่ผมปฏิเสธทุกครั้งก่อน Merge

ยุคนี้ AI ช่วยเขียน Pull Request ใหญ่ๆ เสร็จในไม่กี่นาทีครับ คอขวดจึงไม่ได้อยู่ที่การเขียนโค้ดอีกต่อไป แต่อยู่ที่ **การมองเห็นทางลัดที่ทำให้ระบบจริงพังซึ่งซ่อนอยู่ในโค้ดที่ดูสะอาดเรียบร้อย**

ก่อนอนุญาตให้โค้ดที่ AI ช่วยเขียนขึ้นระบบจริง ผมใช้เวลา **5 นาทีตรวจ Diff** โดยโฟกัสที่ 6 จุดอันตรายที่เจอบ่อยที่สุด ตัวอย่างทั้งหมดด้านล่างเป็น **ข้อมูลจำลอง 100%** เอาไปปรับใช้กับโปรเจกต์ JavaScript/TypeScript + SQL ของคุณได้ทันทีครับ

---

```mermaid
flowchart LR
    A["โค้ด AI (Diff)"] --> B["1. SQL ทำลายข้อมูล"]
    B --> C["2. Fallback เงียบ & กลืน Error"]
    C --> D["3. Query ไม่จำกัด & 4. ลูป N+1"]
    D --> E["5. ล้าง State เหมาเข่ง & 6. เทสหลอก"]
    E --> F["Merge หรือ ปฏิเสธ"]
```

---

## จุดที่ 1 — SQL ทางลัดที่เสี่ยงทำข้อมูลหาย

**ทำไม AI ชอบเขียน:** คำสั่งสั้นๆ บรรทัดเดียวทำให้ผ่านโจทย์เฉพาะหน้าได้ไวที่สุด

**ปฏิเสธ:**

```sql
INSERT OR REPLACE INTO user_profiles (user_id, display_name)
VALUES ('u-demo-1', 'Updated Name');
```

**ผ่านการตรวจ:**

```sql
INSERT INTO user_profiles (user_id, display_name)
VALUES ('u-demo-1', 'Updated Name')
ON CONFLICT(user_id) DO UPDATE SET
  display_name = excluded.display_name;
```

**วิธีเช็กไวๆ:** สแกนไฟล์ Migration ด้วย **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)** (`scan-sql`) แล้วปฏิเสธ `DROP`, `TRUNCATE`, `DELETE` ไร้ `WHERE` และ `INSERT OR REPLACE` บนตารางข้อมูลหลักครับ

---

## จุดที่ 2 — Fallback เงียบๆ และกลืน Error

**ทำไม AI ชอบเขียน:** การใส่ `catch {}` ว่างๆ และค่า default ช่วยไม่ให้ระบบเด้งพังตอนทดลองรันสั้นๆ

**ปฏิเสธ:**

```js
let planTier = "free";
try {
  const row = await getProfile(db, "u-demo-1");
  planTier = row?.plan_tier ?? "free";
} catch {
  // กลืน Error แล้วเผลอบันทึกค่า default ทับของจริง!
}
await saveProfileField(db, "u-demo-1", { plan_tier: planTier });
```

**ผ่านการตรวจ:**

```js
const row = await getProfile(db, "u-demo-1");
if (!row) {
  throw new Error("Profile not found; refusing to overwrite plan_tier.");
}
await saveProfileField(db, "u-demo-1", { plan_tier: row.plan_tier });
```

**วิธีเช็กไวๆ:** ห้ามกลืน Error จากฐานข้อมูล/API เงียบๆ และห้ามนำค่า fallback default เขียนกลับไปทับคอลัมน์จริงเด็ดขาดครับ

---

## จุดที่ 3 — Query ไม่จำกัดขอบเขต (`SELECT *` ไร้ `LIMIT`)

**ทำไม AI ชอบเขียน:** ในฐานข้อมูลทดสอบที่มีแค่ 10 แถว `SELECT *` วิ่งไวและดึงทุกอย่างมาให้หน้าเว็บใช้ได้ทันที

**ปฏิเสธ:**

```sql
SELECT * FROM activity_events ORDER BY created_at DESC;
```

**ผ่านการตรวจ:**

```sql
SELECT event_id, event_type, created_at
FROM activity_events
WHERE user_id = ?
ORDER BY created_at DESC
LIMIT 50;
```

**วิธีเช็กไวๆ:** เลือกเฉพาะคอลัมน์ที่ใช้จริง กรองด้วยคอลัมน์ที่มี Index ใส่ `LIMIT` ชัดเจน และเช็ก `EXPLAIN QUERY PLAN` บนข้อมูลจำลองเสมอครับ

---

## จุดที่ 4 — ลูป `await` เรียงคิวแบบ N+1

**ทำไม AI ชอบเขียน:** เขียนอ่านง่ายเป็นเส้นตรง และผ่านเทสที่มีข้อมูลน้อยๆ โดยไม่ฟ้องความช้า

**ปฏิเสธ:**

```js
const items = [];
for (const id of demoIds) {
  items.push(await fetchItemById(db, id));
}
```

**ผ่านการตรวจ:**

```js
const placeholders = demoIds.map(() => "?").join(", ");
const items = demoIds.length
  ? await db.all(`SELECT item_id, title FROM demo_items WHERE item_id IN (${placeholders})`, demoIds)
  : [];
```

**วิธีเช็กไวๆ:** เมื่อไหร่เห็น `await` อยู่ใน `for` loop ให้ถามทันทีว่ารวมเป็น Batch Query เดียว (`WHERE id IN (...)`) หรือรันขนานแบบจำกัดจำนวน (`Promise.all` เป็นก้อน) ได้ไหม

---

## จุดที่ 5 — ล้าง State ฝั่งเบราว์เซอร์หรือ Cache แบบเหมาเข่ง

**ทำไม AI ชอบเขียน:** ตอน Logout หรือเจอ Error การล้างพื้นที่เก็บข้อมูลฝั่งเบราว์เซอร์ทั้งหมดในบรรทัดเดียวทำให้มั่นใจว่า "เริ่มใหม่สะอาด"

**ปฏิเสธ:**

```js
// การล้างพื้นที่เก็บข้อมูลเบราว์เซอร์ทั้งหมดตอนออกจากระบบ
// จะลบค่าตั้งของผู้ใช้อื่นๆ ไปด้วย (เช่น ธีม ภาษา แบบร่างที่ค้างไว้)
function handleLogout(storage) {
  wipeAllStorageKeys(storage);
}
```

**ผ่านการตรวจ:**

```js
function handleLogout(storage) {
  storage.removeItem("demo_session");
  storage.removeItem("demo_csrf_token");
}
```

**วิธีเช็กไวๆ:** ลบเฉพาะ key ที่เป็นของฟีเจอร์หรือ session นั้นๆ เท่านั้น ห้ามล้างพื้นที่เก็บข้อมูลหรือ Cache ที่ใช้ร่วมกันทั้งแอปครับ

---

## จุดที่ 6 — เทสหลอกที่ผ่านตลอด (Over-Mocked / Tautological Test)

**ทำไม AI ชอบเขียน:** การ mock ฟังก์ชันที่ตัวเองต้องการทดสอบทำให้ขึ้นไฟเขียว 100% ได้ง่ายโดยไม่ได้พิสูจน์การทำงานจริง

**ปฏิเสธ:**

```js
test("preserves plan_tier on upsert", async () => {
  const mockUpsert = async () => ({ user_id: "u-demo-1", plan_tier: "pro" });
  const result = await mockUpsert();
  assert.equal(result.plan_tier, "pro"); // ทดสอบแค่ mock ไม่ได้ทดสอบ query จริง!
});
```

**ผ่านการตรวจ:**

```js
test("preserves omitted columns and catches [A, B] -> [A, C] swap", async () => {
  // รันบน SQLite ในหน่วยความจำจริงหรือชุดข้อมูลจำลอง
  const after = runSyntheticMigration(seedRows);
  assert.equal(after["u-demo-1"].plan_tier, "pro");
  assert.equal(checkInvariants(seedRows, after).passed, true);
});
```

**วิธีเช็กไวๆ:** ถามคำถามเดียวพอ: *"ถ้าผมจงใจทำโค้ดจริงพัง เทสนี้จะแดงไหม?"*

---

## เช็กลิสต์ 5 นาทีก่อนกด Merge (ก๊อปไปใช้ได้ทันที)

- [ ] **ไร้ SQL ทางลัดที่ทำข้อมูลหาย** (`DROP`, `TRUNCATE`, `DELETE` ไร้ `WHERE`, `INSERT OR REPLACE` บนข้อมูลถาวร)
- [ ] **ไร้การกลืน Error หรือบันทึกค่า Fallback default ทับข้อมูลจริง**
- [ ] **ไร้ Query `SELECT *` ที่ขาด `WHERE` (มี Index) หรือ `LIMIT`**
- [ ] **ไร้ลูป `await` N+1** ที่ยิงฐานข้อมูลหรือ API ทีละแถวโดยไม่จำเป็น
- [ ] **ไร้การล้าง State/Cache แบบเหมาเข่ง** — ลบเฉพาะ key ของฟีเจอร์นั้น
- [ ] **ไร้เทสหลอกที่ Mock ตัวเอง** — เทสต้องแดงจริงเมื่อโค้ดพัง

---

**ผู้เขียน:** ณัฐวุฒิ สุรทิน (บูม) — [nuttawut.com](https://nuttawut.com) · [GitHub Profile](https://github.com/nuttawut-suratin)

<sub>หมายเหตุ: ตัวอย่างทั้งหมดในบทความนี้เป็นข้อมูลจำลอง 100% ซอร์สโค้ดหลัก ชื่อตารางจริง และสูตรการทำงานเฉพาะของผลิตภัณฑ์ถูกเก็บเป็นส่วนตัวทั้งหมด ลิขสิทธิ์: All Rights Reserved</sub>
