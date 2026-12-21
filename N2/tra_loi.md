# Sinh viên thực hiện: Phan Trung Kiên

# Mã số sinh viên: N24DTCN048

# Bước 1: Chạy npm test lần đầu

```powershell
> node --test test/*.spec.js

ℹ tests 0
ℹ suites 0
ℹ pass 0
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 5.5668
```

Sau khi chạy test lần đầu thì đã ra 0 kết quả test được chạy. Đây cũng là lý do chính agent báo không có test nào lỗi vì thực tế chẳng có test nào được chạy cả

# Bước 2: vào file package.json để xem lệnh npm test chạy những gì

```js
{
  "name": "todo-app",
  "scripts": { "test": "node --test test/*.spec.js" }
}
```

Nhìn vào đây thì nhận định được npm test chạy những file trong folder test và có đuôi là .spec.js

# Bước 3: Kiểm tra xem trong folder test có gì

```
test/
|--filters.test.js
|--render.test.js
|--tasks.test.js
```

Từ đây có thể suy ra trong file package.json đã ghi sai đuôi từ `.test.js` thành `.spec.js`

# Bước 4: Tiến hành đổi thử đuôi trong file package.json và chạy lại `npm test`

```powershell

> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.2342ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.1589ms)
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (3.4444ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.8372ms)
ℹ tests 4
ℹ suites 0
ℹ pass 3
ℹ fail 1
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 100.0471

✖ failing tests:

test at test\render.test.js:5:1
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (3.4444ms)
  TypeError [Error]: Cannot read properties of undefined (reading 'getFullYear')
      at todayLocal (D:\Phan Trung Kiên - PTIT\AI DRIVEN SOFTWARE DEVELOPMENT\SESSION-01\Exercise_01\N2\starter\todo-app\src\filters.js:2:17)
      at overdue (D:\Phan Trung Kiên - PTIT\AI DRIVEN SOFTWARE DEVELOPMENT\SESSION-01\Exercise_01\N2\starter\todo-app\src\filters.js:8:17)
      at renderTitle (D:\Phan Trung Kiên - PTIT\AI DRIVEN SOFTWARE DEVELOPMENT\SESSION-01\Exercise_01\N2\starter\todo-app\src\render.js:3:13)
      at TestContext.<anonymous> (D:\Phan Trung Kiên - PTIT\AI DRIVEN SOFTWARE DEVELOPMENT\SESSION-01\Exercise_01\N2\starter\todo-app\test\render.test.js:6:22)
      at Test.runInAsyncScope (node:async_hooks:211:14)
      at Test.run (node:internal/test_runner/test:979:25)
      at Test.start (node:internal/test_runner/test:877:17)
      at startSubtestAfterBootstrap (node:internal/test_runner/harness:296:17)
```

4 test đã được chạy thành công nhưng chỉ có 3 test pass còn 1 test fail và sau khi đọc log thì lỗi có liên quan đến đọc hàm `getFullYear`

# Bước 5: Kiểm tra hàm `getFullYear`

```javascript
function todayLocal(now) {
  const y = now.getFullYear();
  const m = String(now.getMonth() + 1).padStart(2, "0");
  const d = String(now.getDate()).padStart(2, "0");
  return `${y}-${m}-${d}`;
}
function overdue(tasks, now) {
  const today = todayLocal(now);
  return tasks.filter((t) => !t.done && t.due < today);
}
module.exports = { todayLocal, overdue };
```

Sau khi kiểm tra file `filters.js` thì nhận ra hàm `todayLocal` có tham số `now` nhưng sau khi kiểm tra lại file `render.js`

```javascript
const { overdue } = require("./filters");
function renderTitle(tasks, now) {
  const n = overdue(tasks).length;
  return `Việc của nhóm · ${n} quá hạn`;
}
module.exports = { renderTitle };
```

Thì tuy có khai báo tham số `now` nhưng trong hàm lại không được truyền vào trong hàm `overdue` dẫn đến lỗi biên dịch.

# Bước 6: Cập nhật lại `overdue` trong hàm `renderTitle` có thêm tham số `now` và chạy lại npm test

```powershell
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (1.9406ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.1923ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.3846ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.7607ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 98.8672
```

Như vậy là toàn bộ test đều được chạy và pass thành công
