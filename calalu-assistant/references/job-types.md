# ชนิดงาน (job types) and the trade vocabulary

Use `calalu_template_starters` for what a shop can actually build — this file is
background so the conversation makes sense, not a substitute for asking the API.

## Contents

- [The groups](#the-groups)
- [What each group needs](#what-each-group-needs)
- [Vocabulary](#vocabulary)
- [Questions worth asking](#questions-worth-asking)

## The groups

| group | ชนิดงาน |
|---|---|
| บานเลื่อน | 2–4 บาน · บานนอกตายตัว F-S-S-F · ยูโรไทย มัลติพ้อยท์ |
| บานตายตัว | บานตายตัว · ช่องแสง |
| บานเปิด / กระทุ้ง | บานกระทุ้ง · บานเปิดเดี่ยว/คู่ · บานเปิดข้างมัลติพ้อยท์ |
| บานสวิง | โช้คพื้น · บานพับ |
| บานรางแขวน | แขวนรางบน |
| บานเฟี้ยม | 2–6 บาน พับข้างเดียวหรือสองข้าง |
| บานเกล็ด | เกล็ดกระจก · เกล็ดอลูมิเนียม |
| มุ้ง | บานเปิด · บานเลื่อน · จีบ · ม้วน |
| บานเปลือย (กระจกเทมเปอร์ ไม่มีวงกบ) | ฉากอาบน้ำตายตัว/บานพับ/บานเลื่อน · ประตูโช้คพื้น · ประตูรางแขวน |
| คิดต่อ ตร.ม. | ผนังกระจกหน้าร้าน · ผนังกั้นห้อง · ผนังม่านกระจก · สกายไลท์ · ฝ้าอลูมิเนียม · ผนังคอมโพสิต · กันสาด · ระแนง |
| คิดต่อเมตร | ราวกันตกกระจก · ระแนงต่อเมตร |

## What each group needs

**บานเลื่อน** — วงกบ 4 ด้าน, และต่อบาน: กล่องเรียบ เสากุญแจ เสาเกี่ยว เสาข้าง
ขาบานบน ขาบานล่าง ฝาปิดธรณี, กระจก, แล้วฮาร์ดแวร์ ล้อ มือจับ ยางกันชน
สักหลาด ยางบานเลื่อน. ตัวเลือก **ประตู/หน้าต่าง** กับ **เสริมกล่องรอบ**
ตำแหน่งไม่เท่ากันทุกจำนวนบาน — 4 บานมีมือจับเรียบที่ 2 บานไม่มี และล้อเป็น 4 ไม่ใช่ 2

**บานเปลือย** — ไม่มีวงกบเลย (`frame: none`) กระจกเทมเปอร์หนา 10–12 มม.
ยึดด้วยแคลมป์หรือรางตัวยู มีค่า **ขัดขอบกระจก** กับ **เจาะรู** เป็นแถวของตัวเอง
ฉากอาบน้ำมียางกันน้ำล่างบานกับซีลข้างผนัง ประตูมี patch บนล่างกับชุดล็อก

**มุ้ง** — เส้นมุ้ง มุมซิ้ง ยางอัด **ผ้ามุ้ง** แล้วแต่แบบ: บานพับ/ล้อ/สปริงม้วน
มุ้งจีบมีค่าการจีบ (ผ้ายาวกว่าช่อง) มุ้งม้วนมีหักกล่องกับหักไกด์
มุ้งไม่มี `pieceKind` ตั้งต้น — ต้องถามว่าติดกับประตูหรือหน้าต่าง

**บานเฟี้ยม** — รางบน รางนำล่าง (ตัวเลือก) กรอบบานทุกบาน บานพับระหว่างบาน
ตัวแขวน ชุดแกนหมุนที่บานตายตัว กลอนล่างบน (ตัวเลือก)
จำนวนบานพับขึ้นกับความสูง และบานแรกของแต่ละกองอยู่กับแกนหมุน ไม่ใช้ตัวแขวน

**คิดต่อ ตร.ม. / เมตร** — ไม่มีบาน ไม่มีผัง มีตำแหน่งเดียวคือ **อัตรา** ซึ่งต้องเป็น
วัสดุของร้านที่มีราคาต่อ ตร.ม. หรือต่อเมตร ปริมาณที่คิดบิลปัดตามขั้นที่ตั้งไว้
(เช่น 0.01 แบบปัดครึ่งขึ้น) ค่าแรงมีได้แค่ต่อหน่วยพื้นที่/ความยาว กับค่าติดตั้งคงที่

## Vocabulary

| คำ | คืออะไร |
|---|---|
| วงกบ | the outer frame: บน ล่าง ข้าง |
| กรอบบาน / ขาบาน | the sash frame |
| กล่องเรียบ | the flat box section across a sliding opening |
| เสากุญแจ / เสาเกี่ยว / เสาข้าง | lock post / hook post / side post |
| ฝาปิดธรณี | sill cap |
| ซอยกลาง / คานกลาง | mid-rail / transom |
| เสากลาง | mullion |
| คิ้ว / ตบเรียบ | bead / flat trim |
| สักหลาด | the felt strip a sliding sash runs on |
| ยางอัด / ยางซีล | compression gasket / seal |
| วิทโก้ / ขาค้ำ | the stay on a top-hung sash |
| โช้คพื้น | floor spring |
| แคลมป์ / ฉากยึด | glass clamp / wall bracket |
| รางตัวยู | U-channel |
| ขัดขอบกระจก | polished glass edge, charged per metre |
| เจาะรู | a drilled hole, charged per hole |
| ตร.ฟ / ฟุตช่าง | sq ft, the unit glass is sold in |
| ชุด | one complete piece |

## Questions worth asking

Ask these rather than assuming — each one has caused a wrong price before.

1. **ประตูหรือหน้าต่าง** on บานเลื่อน. Not "add a door?" — it is one or the
   other, and it changes both the hardware and the aluminium.
2. **สีอลูมิเนียมและความหนาเส้น**, and **ชนิดกับความหนากระจก**. Never guessed.
   Show what the shop stocks and let them pick.
3. **ค่าแรงคิดต่อบานหรือต่อชุด.** A figure without its basis is half an answer,
   and on a 4-leaf piece the two differ by four times.
4. **ค่าแรงกระจกคิดด้วยไหม**, and at what rate per ตร.ฟ.
5. **ระยะหักกระจก** where the family has one — it changes the band the pane
   lands in, and therefore the price.
6. **ตัวเลือกที่เปิดหรือปิด** — รางนำล่าง, กลอน, คาดกลาง, ซิลิโคน. A row that
   is off prices at nothing; a row that is on but has no material blocks the
   draft.
7. **จำนวนบานและทิศทางเลื่อน/พับ** before building anything, since the positions
   themselves depend on the count.

When a quantity looks wrong to the shop, the recipe's own evidence note usually
says where it came from — a workbook sheet and cell, or a manufacturer
catalogue. A number from a catalogue rather than from their own sheet is the one
to confirm with them, because hardware counts are specific to the system a shop
actually buys.
