# Lab L4 · answers.md (TH)

ชื่อ-สกุล: นัฐกรณ์ ไพรพฤกษ์
รหัสนักศึกษา: 67104638
ลิงก์ repo: https://github.com/xZhyNeptune/lab04_navigation

## Q1 · Story สู่โค้ด
แต่ละหน้าจอและลูกศร ตอบ story ข้อไหน? เลือกลูกศรหนึ่งเส้นบนแผนผัง แล้วชี้บรรทัด push/pop ที่ตรงกันในโค้ดของคุณ

-หน้า HomeScreen ตอบโจทย์ข้อ S1 เพราะเป็นหน้าแรกที่รวมรายการงานทั้งหมดไว้ ส่วนทางไป-กลับ AddScreen ตอบข้อ S2 (เพิ่มงานใหม่), ทางไป-กลับ DetailScreen ตอบข้อ S3 (เปิดดูงานแล้วกดทำเสร็จ) และปุ่ม Back ที่คืนค่า null จากทั้งสองหน้าตอบข้อ S4 เพราะย้อนกลับแล้วรายการเดิมไม่หาย
ขาไป (push): อยู่ในไฟล์ lib/screens/home_screen.dart ฟังก์ชัน _openAdd() บรรทัดfinal task = await Navigator.push(context, MaterialPageRoute<Task>(builder: (_) => const AddScreen()));
ขากลับ (pop): อยู่ในไฟล์ lib/screens/add_screen.dart บรรทัด
Navigator.pop(context, Task(t));

## Q2 · การไหลของข้อมูล
ทำไม Detail รับ Task ทาง constructor และ Home `await` ผลลัพธ์ แทนที่หน้าจออื่นจะแก้ลิสต์ของ Home เอง? ถ้าผู้ใช้กด back ค่าที่ได้คืออะไร และโค้ดคุณรับมืออย่างไร?

-ที่ให้ DetailScreen รับ Task ผ่าน constructor ก็เพื่อให้หน้านี้รู้ว่าต้องโชว์งานชิ้นไหนโดยไม่ต้องไปยุ่งกับตัวแปรลิสต์ของหน้าอื่น ส่วนที่ให้ HomeScreen เป็นคนรอรับผลลัพธ์ด้วย await แล้วกลับมาแก้ลิสต์เอง ก็เพื่อให้ Home เป็นคนคุมข้อมูลอยู่ที่เดียว โค้ดจะได้ไม่ผูกมัดกันและจัดการ setState ได้ง่าย
ถ้าผู้ใช้กดปุ่ม Back ค่าที่ส่งกลับมาจะเป็น null โค้ดเลยดักไว้ด้วย if (!mounted || task == null) return; ใน _openAdd() และ if (!mounted || done != true) return; ใน _openDetail() เพื่อให้หยุดทำงานทันที ลิสต์เดิมจะได้ไม่เปลี่ยนและแอปไม่เด้ง 

## Q3 · Lifecycle
log ของคุณแสดงลำดับอะไร (วาง log จริง) เพราะอะไร และแอปจริงควรบันทึกอะไรใน `onPause`?

-Detail: initState
App: paused
Detail: dispose
ลำดับขึ้นแบบนี้เพราะตอนกดเปิดเข้าหน้า Detail ตัว initState จะทำงานก่อนเป็นอันดับแรก พอกดปุ่ม Home พับแอปไปอยู่เบื้องหลัง paused ก็จะทำงาน และพอกลับเข้าแอปแล้วกด Back ปิดหน้า Detail ออกจาก Stack ตัว dispose ถึงจะทำงานเป็นลำดับสุดท้าย   ในแอปจริงควรใช้ onPause เซฟข้อมูลที่ผู้ใช้ทำค้างไว้ลงเครื่อง (local storage) เช่น รายการ task ที่เพิ่งเพิ่มหรือแก้ไข รวมถึงข้อความที่กำลังพิมพ์ค้างอยู่ในฟอร์ม เผื่อระบบปิดแอปตอนพับจอไปข้อมูลจะได้ไม่หาย

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | + → พิมพ์ “Lab report” → Enter | แถวใหม่ “Lab report” สถานะ Open | ผ่าน กลับหน้า Home แล้วมีแถว Lab report สถานะ Open เพิ่มขึ้นมา |
| Boundary | + → พิมพ์แต่ช่องว่าง → Enter | อยู่หน้า Add ไม่มีอะไรเพิ่ม | ผ่าน ยังค้างอยู่หน้า Add เหมือนเดิม ไม่มีงานเพิ่ม |
| Failure | + → กดลูกศร back โดยไม่พิมพ์ | กลับ Home ลิสต์ไม่เปลี่ยน ไม่ crash | ผ่าน กลับหน้า Home ลิสต์เดิมอยู่ครบ แอปไม่เด้ง |
| Normal | แตะแถว → Mark done | แถวนั้นแสดง Done | ผ่าน กลับหน้า Home แล้วแถวนั้นเปลี่ยนเป็น Done |
| Lifecycle | เปิดแถว → ปุ่ม Home → เปิดแอปอีกครั้ง → back | initState → paused → dispose | ผ่าน Debug Console ขึ้น `Detail: initState` → `App: paused` → `Detail: dispose` ตามลำดับ |

## การใช้ AI
-ใช้ในการช่วย comit เเก้บัคโค้ด ตรวจคำตอบ แปลภาษาคำตอบเป็นภาษาอังกฤษ และเจนภาพ 67104638_L4_S4.png

---

# Lab L4 · answers.md (EN)

Name: Natthakon Phaiphuek
Student ID: 67104638
Repo link: https://github.com/xZhyNeptune/lab04_navigation

## Q1 · From Story to Code
Which user story does each screen and navigation arrow correspond to? Select one arrow from the diagram and point to the corresponding `push`/`pop` line in your code.

- The `HomeScreen` addresses story S1, as it serves as the initial screen displaying the complete list of tasks. The navigation to and from `AddScreen` corresponds to S2 (adding a new task), while the navigation to and from `DetailScreen` corresponds to S3 (viewing a task and marking it as complete). The "Back" button—which returns `null` from both screens—corresponds to S4, ensuring that the existing list remains intact upon returning.
Navigation (push): Found in `lib/screens/home_screen.dart` within the `_openAdd()` function: `final task = await Navigator.push(context, MaterialPageRoute<Task>(builder: (_) => const AddScreen()));`
Return (pop): Found in `lib/screens/add_screen.dart` at the line:
`Navigator.pop(context, Task(t));`

## Q2 · Data Flow
Why does `DetailScreen` receive a `Task` via its constructor, and why does `HomeScreen` `await` the result, rather than having other screens modify the list directly? If the user presses "Back," what value is returned, and how does your code handle it?

- `DetailScreen` receives a `Task` via its constructor so that it knows which specific task to display without needing to access the list variable belonging to another screen. Meanwhile, `HomeScreen` awaits the result and updates the list itself, ensuring that `HomeScreen` remains the single source of truth for the data. This approach decouples the code and simplifies `setState` management.
If the user presses the "Back" button, the returned value is `null`. The code handles this using checks such as `if (!mounted || task == null) return;` in `_openAdd()` and `if (!mounted || done != true) return;` in `_openDetail()`, which ensure that execution stops immediately. This ensures the original list remains unchanged and the app does not crash.

## Q3 · Lifecycle
What sequence is shown in your logs (please include the actual logs), why does this occur, and what should an app typically record within `onPause`?

-Detail: initState
App: paused
Detail: dispose
This sequence occurs because, when navigating to the Detail screen, `initState` is triggered first. Upon pressing the Home button—which moves the app to the background—the `paused` state is triggered. Finally, when returning to the app and pressing the Back button to remove the Detail screen from the stack, `dispose` is called. In a real-world application, `onPause` should be used to save the user's current progress to local storage—such as newly added or edited tasks, or text currently being typed into a form—ensuring that data is not lost should the system terminate the app while it is in the background.


## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | + → type “Lab report” → Enter | new row “Lab report”, Open | Passed — returned to Home and added a new “Lab report” row with status Open |
| Boundary | + → type only spaces → Enter | stays on Add, nothing added | Passed — stayed on Add screen, no task was added |
| Failure | + → back arrow, nothing typed | Home, list unchanged, no crash | Passed — returned to Home, existing list remained unchanged with no crash |
| Normal | tap a row → Mark done | that row shows Done | Passed — returned to Home and the selected row updated to Done |
| Lifecycle | open a row → Home button → reopen the app → back | initState → paused → dispose | Passed — Debug Console logged `Detail: initState` → `App: paused` → `Detail: dispose` in order |

## AI use
(Did you use AI? Which tool, and for what? If not, write “none”.)
-Used for assisting with code bug fixes, verifying answers, translating answers into English, and generating the image 67104638_L4_S4.png.