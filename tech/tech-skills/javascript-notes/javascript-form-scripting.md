---
title: JavaScript<表单脚本>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<表单脚本>

> **一句话**：表单脚本的两层职责是「基础校验（减少无效往返）」与「增强控件（补齐原生做不到的能力）」；无论前端做得多好，服务端都必须重新校验——前端校验负责体验，服务端校验负责安全。

## 背景：表单脚本解决什么问题

JavaScript 最初的一个应用，就是分担服务器处理表单的责任，打破处处依赖服务器的局面。尽管目前的 Web 和 JavaScript 已经有了长足的发展，但 Web 表单的变化并不明显。由于 Web 表单没有为许多常见的任务提供现成的解决手段，很多开发人员不仅会在验证表单时使用 JavaScript，而且还增强了一些标准表单控件的默认行为。

这段话里有两个层次：

1. **基础职责**：在把数据发给服务器之前，在浏览器里做校验和加工，减少无效往返、给出即时反馈；
2. **增强职责**：标准控件能力有限（日期选择、级联下拉、实时搜索建议、文件拖拽上传、富文本输入），需要脚本补齐。

理解表单脚本的关键在于分清**两种校验**：浏览器内置的约束校验（HTML 属性 + Constraint Validation API）与自定义 JS 校验。前者不写代码就能生效、体验统一；后者用于复杂规则。**无论哪一种，前端校验都只是体验优化，服务端必须重新校验**，因为前端代码可以被绕过。

```mermaid
flowchart TD
    A[用户填写表单] --> B[第一道 浏览器约束校验<br/>required pattern min max type]
    B -->|不通过| C[浏览器提示并聚焦<br/>invalid 事件 不冒泡]
    B -->|通过| D[第二道 自定义 JS 校验<br/>submit 事件里 checkValidity]
    D -->|不通过| E[阻止提交 preventDefault<br/>展示自定义错误]
    D -->|通过| F[前端加工 FormData 提交]
    F --> G[第三道 服务端校验<br/>唯一的安全边界]
    G -->|不通过| H[返回错误 保留用户输入]
    G -->|通过| I[入库成功]
    C --> A
    E --> A
    H --> A
```

图解说明：

- 三道关卡各管一件事：原生属性管「格式与必填」，JS 管「复杂业务规则」，服务端管「安全」。
- 前两道都发生在浏览器里，用户可以关掉 JS、改 DOM 属性、直接发请求——所以它们只算体验优化。
- 校验失败时的正确姿势是**保留输入、聚焦第一个出错字段**，而不是清空表单或直接禁用提交按钮。

## 一、表单基础

### 1.1 表单元素与提交方式

```html
<form id="order" action="/order/submit" method="post">
  <label for="name">姓名</label>
  <input id="name" name="name" type="text" required>

  <label for="qty">数量</label>
  <input id="qty" name="qty" type="number" min="1" max="99" value="1">

  <button type="submit">提交</button>
  <button type="reset">重置</button>
</form>
```

表单提交有几种途径：点击 `type="submit"` 的按钮；在文本框里按回车（会触发默认提交按钮）；调用 `form.submit()`；调用 `form.requestSubmit()`（较新的 API，会触发校验与 submit 事件）。

### 1.2 submit 与 reset 事件

点击提交按钮时，表单先触发 `submit` 事件。**在 `submit` 事件处理函数中调用 `preventDefault()` 即可阻止表单提交**，这是做前端校验、AJAX 提交的标准入口。

```js
const form = document.getElementById('order');

form.addEventListener('submit', function (event) {
  event.preventDefault();  // 阻止默认提交，由脚本接管

  const data = new FormData(form);
  console.log('准备提交：', Object.fromEntries(data.entries()));
  // 输出示例：{ name: "张三", qty: "2" }
});
```

两个必须分清的区别：

| 调用 | 是否触发 `submit` 事件 | 是否执行约束校验 |
| --- | --- | --- |
| 用户点击提交按钮 / 回车 | 是 | 是 |
| `form.submit()` | **否** | **否** |
| `form.requestSubmit()` | 是 | 是 |

`reset` 事件同理：通过 `form.reset()` 或点击重置按钮触发，默认行为是把所有字段恢复到初始值，可以在处理函数中 `preventDefault()` 阻止。

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as form 元素
    participant V as 约束校验
    participant J as 你的 submit 处理函数
    U->>F: 点击提交按钮 或 按回车
    F->>V: 先做约束校验
    alt 校验不通过
      V-->>U: 显示提示 触发 invalid 事件（不冒泡）
      Note over F: 提交被中止 不会触发 submit
    else 校验通过
      V->>J: 触发 submit 事件
      alt 处理函数调用 preventDefault
        J->>J: 收集 FormData 走 fetch 提交
      else 未阻止
        J->>F: 浏览器按 action 与 method 正常提交
      end
    end
    Note over F: form.submit() 完全跳过校验与 submit 事件
    Note over F: form.requestSubmit() 则两条都会走
```

图解说明：

- 顺序很重要：**约束校验先于 `submit` 事件**，所以校验不通过时你的提交处理函数根本不会执行。
- `form.submit()` 是「后门」：不触发 `submit` 事件也不校验，做拦截或 AJAX 提交应使用 `requestSubmit()`。
- 走 `preventDefault()` 这条路时，表单数据建议用 `new FormData(form)` 收集，文件也能一并带上。

### 1.3 通过 `form.elements` 访问字段

`form.elements` 是一个包含所有表单字段的集合（`HTMLFormControlsCollection`），既可以按下标访问，也可以按 `name` 访问：

```js
const form = document.getElementById('order');
console.log(form.elements.length);       // 字段总数
console.log(form.elements[0].name);      // 第一个字段的 name

const qty = form.elements.qty;           // 按 name 访问（等价于 form.elements['qty']）
console.log(qty.value);                  // 输出 "1"
```

> 注意：**按 name 访问时，返回的不一定是单个元素**。如果多个控件共用同一个 `name`（典型的就是单选按钮组），`form.elements[name]` 返回的是一个 `RadioNodeList`，需要按 `length` / 下标处理。

```text
表单的对象结构（form.elements 是唯一的入口）

  form#order
  ├── elements  ← HTMLFormControlsCollection
  │   ├── [0] input#name   name="name"   → 按下标访问
  │   ├── [1] input#qty    name="qty"    → 按下标访问
  │   ├── [2] button[type=submit]        → 不提交自身
  │   └── ["pay"]  → RadioNodeList（同名的一组）
  │        ├── input[type=radio] value=wx  checked
  │        └── input[type=radio] value=ali
  └── 提交时的键值来源：只有「带 name + 未 disabled」的控件

  同名返回集合的三种典型场景
    radio 组      → RadioNodeList
    checkbox 组   → 同名多个
    select multiple → 多值，序列化时要逐个输出
```

图解说明：

- `form.elements` 同时支持**下标**与 **name** 两种访问方式，按 name 拿到的可能是集合而不是单个元素。
- 排查「表单数据丢了」按这张图从上往下看：有没有 `name`、是不是 `disabled`、是不是未选中的单选/复选、是不是文件域。
- `disabled` 与 `readOnly` 的区别也在这里：前者不提交也不校验，后者不能改但照常提交。

## 二、表单字段的共性

所有表单控件都继承自 `HTMLFormControlElement`，因此有一组通用成员：

| 成员 | 说明 |
| --- | --- |
| `value` | 当前值（文件域返回的是文件路径而非内容） |
| `disabled` | 是否禁用；禁用字段**不会提交**，也不参与校验 |
| `readOnly` | 只读，值不能改但**仍会提交** |
| `form` | 所属表单元素（即使字段在 `<form>` 标签之外，靠 `form` 属性关联也能找到） |
| `type` | 控件类型（文本框为 `text`，下拉为 `select-one`/`select-multiple` 等） |
| `name` | 提交时使用的键名 |
| `tabIndex` | Tab 键顺序 |
| `autofocus` | 页面加载后是否自动获得焦点 |

> 重要规则：**只有带 `name` 属性的控件才会被提交**。`disabled` 的控件不会提交；`readOnly` 的会提交。这两点是排查“表单数据丢了”时最先要检查的地方。

通用事件：

- `focus` / `blur`：获得/失去焦点（不冒泡）；
- `focusin` / `focusout`：同上，但会冒泡，适合做事件委托；
- `change`：值**改变且失去焦点**后触发（文本框）；选择框、单选、复选则在选中改变时立刻触发；
- `input`：值**每次变化**都触发（文本类控件），适合做实时搜索、字符计数。

```js
const nameInput = document.getElementById('name');

nameInput.addEventListener('input', () => {
  // 实时字符计数
  document.getElementById('counter').textContent = `${nameInput.value.length} / 20`;
});

nameInput.addEventListener('change', () => {
  console.log('输入结束，最终值：', nameInput.value);
});
```

```text
文本框上四个事件的触发时机（以「输入 abc 后点到别处」为例）

  时间轴 ────────────────────────────────────────────────────────►
  聚焦        敲 a   敲 b   敲 c      点击别处
   │           │      │      │          │
   ├─ focus    │      │      │          ├─ blur
   │           │      │      │          │
   ├─ focusin  │      │      │          ├─ focusout
   │           │      │      │          │
   │        input   input   input       │
   │           │      │      │          │
   └───────────┴──────┴──────┴──────────┴─ change（值变了 + 失去焦点 才触发）

  focus / blur      不冒泡   → 只能绑在元素自己身上
  focusin / focusout 会冒泡  → 适合在 form 上做事件委托
  input             每次变化 → 实时搜索 字符计数
  change            结束一次编辑 → 失焦校验 提交前加工
```

图解说明：

- `input` 与 `change` 的区别是「每次变化」还是「一次编辑结束」，做实时提示必须用 `input`。
- `focus`/`blur` 不冒泡，想在表单上统一监听焦点流转请改用 `focusin`/`focusout`。
- 选择框、单选、复选上的 `change` 在**选中改变时立刻触发**，不需要等失去焦点——这是最容易搞混的一点。

## 三、文本框

### 3.1 文本框与文本域

单行文本框 `<input type="text">` 与多行文本域 `<textarea>` 的核心都是 `value`。

- `textbox.value` 读写当前值（`<textarea>` 的 `value` 是当前内容，初始内容写在标签体内）；
- `textbox.defaultValue` 是 HTML 里写的初始值，`reset()` 会恢复到它；
- `maxlength` 属性限制字符数（**超长时会被截断，不是报错**）；
- `textbox.select()` 选中全部文本（需要先 `focus()` 才能可靠生效）；
- `selectionStart` / `selectionEnd` 读取选区起止位置；`setSelectionRange(start, end)` 精确设置选区（部分 `input` 类型不支持，如 `email`、`number`，以具体浏览器为准）；
- `textbox.readOnly` 设为 `true` 可以防止用户修改。

```js
const input = document.getElementById('name');

input.focus();
input.select();                                   // 全选
console.log(input.selectionStart, input.selectionEnd); // 例如 0 3

input.setSelectionRange(1, 3);                    // 选中第 2~3 个字符
console.log(input.value.substring(
  input.selectionStart, input.selectionEnd));     // 输出被选中的片段
```

### 3.2 自动切换焦点

一个经典增强：每格输入满固定长度后自动跳到下一格（手机号、验证码、序列号）。

```js
const boxes = Array.from(document.querySelectorAll('.code-box'));

boxes.forEach((box, i) => {
  box.addEventListener('input', () => {
    if (box.value.length === box.maxLength && boxes[i + 1]) {
      boxes[i + 1].focus();
    }
  });
  box.addEventListener('keydown', (e) => {
    if (e.key === 'Backspace' && box.value === '' && boxes[i - 1]) {
      boxes[i - 1].focus();
    }
  });
});
```

注意两点：自动跳焦点要同时处理退格（删除后跳回上一格），以及粘贴长文本时不要跳错格；并且不要因此破坏粘贴、撤销等原生行为。

### 3.3 过滤输入

限制只能输入数字：

```js
const numeric = document.getElementById('qty');
numeric.addEventListener('input', () => {
  const cleaned = numeric.value.replace(/[^\d]/g, '');
  if (cleaned !== numeric.value) {
    numeric.value = cleaned;   // 回写过滤后的值
  }
});
```

更好的做法是配合 HTML 原生属性（`type="number"`、`pattern`、`inputmode="numeric"`），把过滤交给浏览器和输入法；纯 JS 过滤要小心**破坏光标位置**——直接改 `value` 会把光标移到末尾，只适合简单场景。

## 四、选择框

`<select>` 是所有表单控件里 API 最复杂的一个。

```html
<select id="city" name="city">
  <option value="">请选择</option>
  <option value="bj">北京</option>
  <option value="sh" selected>上海</option>
  <option value="gz">广州</option>
</select>
```

关键成员：

```js
const sel = document.getElementById('city');

console.log(sel.type);          // "select-one"（单选）或 "select-multiple"
console.log(sel.value);         // "sh"（当前选中项的 value）
console.log(sel.selectedIndex); // 2（当前选中项下标）

console.log(sel.options.length);          // 4
console.log(sel.options[2].value);        // "sh"
console.log(sel.options[2].text);         // "上海"
console.log(sel.options[2].selected);     // true

// 动态增删选项
const opt = document.createElement('option');
opt.value = 'sz';
opt.text = '深圳';
sel.add(opt, sel.options.length);   // 追加到末尾
// sel.add(opt, sel.options[1]);    // 插入到指定位置
// sel.remove(0);                    // 删除第一项

// 单选：直接设置 selectedIndex
sel.selectedIndex = 1;              // 选中“北京”
console.log(sel.value);             // "bj"

// 多选：遍历 options 收集所有 selected
const multi = document.getElementById('tags'); // <select multiple>
const chosen = Array.from(multi.options)
  .filter((o) => o.selected)
  .map((o) => o.value);
console.log('已选标签：', chosen);   // 例如 ["a", "c"]
```

`option` 的 `value` 缺省时取其文本内容；`text` / `label` 用于显示。多选框要用 `multiple` 属性并配合 `size`。

```text
select 的对象结构与两种取值方式

  select#city  (type = "select-one" 或 "select-multiple")
  ├── selectedIndex → 2        当前选中项的下标（单选用它最省事）
  ├── value        → "sh"      当前选中项的 value（单选）
  └── options      → HTMLOptionsCollection
       ├── [0] option  value=""    text="请选择"  selected=false
       ├── [1] option  value="bj"  text="北京"    selected=false
       ├── [2] option  value="sh"  text="上海"    selected=true
       └── [3] option  value="gz"  text="广州"    selected=false

  单选取值：sel.value  或  sel.options[sel.selectedIndex].value
  多选取值：遍历 options 收集所有 selected === true 的项

  增删改
    清空     select.options.length = 0      （比逐个 remove 快）
    追加     select.add(new Option(text, value))
    指定位置 select.add(opt, index)
    删除     select.remove(index)
```

图解说明：

- `selectedIndex` 与 `options` 是两个视角：前者说「选的是第几个」，后者说「有哪些可选」。
- 多选没有单一 `value`，必须遍历 `options` 收集 `selected` 为真的项。
- 级联选择的核心动作就是「清空 + 重新 add」，清空用 `options.length = 0` 效率最高。

### 4.1 级联选择

省/市/区级联是选择框最典型的增强用法：前一级变化时重建后一级的选项。

```js
const DATA = {
  浙江省: ['杭州市', '宁波市', '温州市'],
  广东省: ['广州市', '深圳市', '东莞市']
};

const provSel = document.getElementById('province');
const citySel = document.getElementById('city');

function fill(select, items) {
  select.options.length = 0;                 // 清空现有选项
  const placeholder = new Option('请选择', '');
  select.add(placeholder);
  items.forEach((name) => select.add(new Option(name, name)));
}

fill(provSel, Object.keys(DATA));
fill(citySel, []);

provSel.addEventListener('change', () => {
  fill(citySel, DATA[provSel.value] || []);
  console.log('已切换省份：', provSel.value);
});
```

实现要点：清空选项用 `select.options.length = 0` 比逐个 `remove` 更快；用 `new Option(text, value)` 构造比 `document.createElement('option')` 简洁；初始化时要主动触发一次默认值填充，否则第二级是空的。

## 五、单选与复选框

复选框和单选按钮的 `value` 是提交给服务器的值，与“是否选中”无关——**是否选中看 `checked` 属性**。

```html
<label><input type="radio" name="pay" value="wx" checked> 微信</label>
<label><input type="radio" name="pay" value="ali"> 支付宝</label>
<label><input type="checkbox" name="agree" id="agree"> 我已阅读协议</label>
```

```js
// 读取单选按钮组（同 name，返回 RadioNodeList）
const pay = document.getElementById('order').elements.pay;
console.log(pay.value);   // "wx"（当前选中的值）

// 复选框：checked 才是关键
const agree = document.getElementById('agree');
console.log(agree.checked);  // false

agree.addEventListener('change', () => {
  document.getElementById('submitBtn').disabled = !agree.checked;
  console.log('协议勾选状态：', agree.checked);
});
```

同 `name` 的单选按钮天然互斥；跨组的联动需要脚本处理。`change` 事件在复选框和单选按钮上是选中状态一变就触发，不需要等失去焦点。

## 六、文件输入

`<input type="file">` 是唯一能让用户把本地文件交给网页的原生控件。

```html
<input id="avatar" type="file" accept="image/png,image/jpeg" multiple>
```

```js
const fileInput = document.getElementById('avatar');

fileInput.addEventListener('change', () => {
  const files = fileInput.files;       // FileList（类数组）
  if (!files || files.length === 0) {
    console.log('未选择文件');
    return;
  }

  Array.from(files).forEach((file) => {
    console.log('文件名：', file.name);
    console.log('类型：', file.type);       // 例如 "image/png"
    console.log('大小（字节）：', file.size);
    console.log('最后修改：', file.lastModified);
  });
});
```

用 `FileReader` 读取内容：

```js
const file = fileInput.files[0];
const reader = new FileReader();

reader.onload = (e) => {
  console.log('读取结果（data URL）前 40 字符：', e.target.result.slice(0, 40));
  document.getElementById('preview').src = e.target.result; // 图片预览
};
reader.onerror = () => console.error('读取失败：', reader.error);

reader.readAsDataURL(file);   // 读成 data URL，适合图片预览
// reader.readAsText(file, 'utf-8'); // 读成文本，适合日志/CSV
// reader.readAsArrayBuffer(file);   // 读成二进制，适合自定义解析
```

要点与注意事项：

- `accept` 只是**过滤器式的提示**，用户仍可切换到“所有文件”，服务端必须再校验类型与大小；
- 必须在 `change` 事件里读取 `files`，它不会长期保留；
- `FileReader` 是异步的，且**结果只能通过回调/事件获取**，不是直接 return；
- 大文件读取会占用内存，不要一次性读超大文件；`File` 还支持 `slice()` 分片；
- 拖拽上传通过 `dragover`（`preventDefault`）+ `drop` 事件，从 `event.dataTransfer.files` 取得文件。

## 七、表单序列化

所谓序列化，就是把表单数据整理成可提交/可存储的字符串或对象。

### 7.1 FormData（推荐）

```js
const form = document.getElementById('order');
const fd = new FormData(form);

// 遍历（常用）
for (const [key, value] of fd.entries()) {
  console.log(key, '=', value);
}

// 转成普通对象（多值字段会只剩最后一个，慎用）
const obj = Object.fromEntries(fd.entries());
console.log(obj);

// 追加/修改
fd.append('remark', '加急');
fd.set('qty', '3');

// 配合 fetch 提交（multipart/form-data，fetch 会自动设置正确的 Content-Type）
fetch('/order/submit', { method: 'POST', body: fd })
  .then((res) => res.json())
  .then((data) => console.log('服务端返回：', data))
  .catch((err) => console.error('提交失败：', err));
```

`new FormData(form)` 会自动收集所有**带 name、未禁用**的字段，包括文件。`fetch` 传 `FormData` 时不要手动设置 `Content-Type`，浏览器会自动带上 boundary。

### 7.2 URL 编码字符串

如果需要 `application/x-www-form-urlencoded` 格式的字符串：

```js
function serialize(form) {
  const parts = [];
  Array.from(form.elements).forEach((field) => {
    if (!field.name || field.disabled) return;         // 无 name 或被禁用的不提交
    const type = field.type;
    if (['submit', 'button', 'reset', 'file'].includes(type)) return; // 这些不提交

    if ((type === 'checkbox' || type === 'radio') && !field.checked) return;
    if (field.tagName === 'SELECT' && field.multiple) {
      Array.from(field.options)
        .filter((o) => o.selected && o.value !== '')
        .forEach((o) => parts.push(
          encodeURIComponent(field.name) + '=' + encodeURIComponent(o.value)));
      return;
    }
    parts.push(encodeURIComponent(field.name) + '=' + encodeURIComponent(field.value));
  });
  return parts.join('&');
}

console.log(serialize(document.getElementById('order')));
// 输出示例："name=%E5%BC%A0%E4%B8%89&qty=2&pay=wx&agree=on"
```

关键是**对键和值都做 `encodeURIComponent`**，否则中文、`&`、`=` 会破坏结构。

```mermaid
flowchart TD
    A[遍历 form.elements 的每个字段] --> B{有 name 吗?}
    B -->|没有| X[跳过 不提交]
    B -->|有| C{disabled 吗?}
    C -->|是| X
    C -->|否| D{type 属于 submit button reset file?}
    D -->|是| X
    D -->|否| E{是 checkbox 或 radio?}
    E -->|是| F{checked 吗?}
    F -->|否| X
    F -->|是| Y[输出 name=value]
    E -->|否| G{是 select multiple?}
    G -->|是| H[遍历 options 输出所有 selected]
    G -->|否| Y
    Y --> Z[键值都做 encodeURIComponent 后用 & 连接]
    H --> Z
```

图解说明：

- 这棵树就是「手写序列化」的全部规则，漏掉任何一个判断都会造成数据丢失或多余字段。
- 用 `new FormData(form)` 可以省掉整棵树：它自动遵守「有 name、未 disabled」这条规则，并且能带上文件。
- 手写 URL 编码时**键和值都要编码**，否则中文、`&`、`=` 会破坏 `a=1&b=2` 的结构。

## 八、约束校验 API

HTML5 提供了一套不写 JS 就能生效的校验机制，属性写在标签上：

```html
<form id="signup" novalidate>
  <input id="email" name="email" type="email" required>
  <input id="pwd" name="pwd" type="password" required minlength="8">
  <input id="age" name="age" type="number" min="18" max="120">
  <input id="code" name="code" pattern="[A-Z]{3}-\d{4}" placeholder="ABC-1234">
  <button type="submit">注册</button>
</form>
```

常用属性：

| 属性 | 作用 |
| --- | --- |
| `required` | 必填 |
| `min` / `max` / `step` | 数值范围与步长 |
| `minlength` / `maxlength` | 文本长度 |
| `pattern` | 正则匹配（默认自带 `^(?:...)$` 包裹，注意整串匹配） |
| `type` | `email`、`url`、`tel` 等带来内置格式校验 |
| `novalidate`（写在 form 上） | 关闭浏览器自动校验，改由脚本接管 |
| `formnovalidate`（写在提交按钮上） | 仅这个按钮跳过校验 |

JS 侧接口：

```js
const form = document.getElementById('signup');
const email = document.getElementById('email');

form.addEventListener('submit', (event) => {
  event.preventDefault();

  if (!form.checkValidity()) {          // 整表校验
    // 找到第一个不合法的字段并聚焦
    const firstInvalid = form.querySelector(':invalid');
    if (firstInvalid) firstInvalid.focus();
    console.warn('校验未通过');
    return;
  }
  console.log('校验通过，可以提交');
});

// 自定义错误信息
email.addEventListener('input', () => {
  email.setCustomValidity('');          // 先清空，否则旧错误会一直存在
  if (email.value && !email.value.endsWith('@example.com')) {
    email.setCustomValidity('请使用公司邮箱');
  }
});

// 读取校验状态
function report(input) {
  const v = input.validity;
  console.log({
    valid: v.valid,
    valueMissing: v.valueMissing,       // 必填未填
    typeMismatch: v.typeMismatch,       // 类型不匹配（email/url）
    patternMismatch: v.patternMismatch, // 正则不匹配
    tooShort: v.tooShort,
    tooLong: v.tooLong,
    rangeUnderflow: v.rangeUnderflow,
    rangeOverflow: v.rangeOverflow,
    stepMismatch: v.stepMismatch,
    customError: v.customError,         // setCustomValidity 设置了非空消息
    message: input.validationMessage    // 浏览器生成的提示文案（因浏览器而异）
  });
}
report(email);

// invalid 事件：字段校验失败时触发
form.addEventListener('invalid', (e) => {
  console.log('字段校验失败：', e.target.name);
}, true);  // invalid 不冒泡，需要捕获阶段监听
```

> `invalid` 事件**不冒泡**，要在 `form` 上统一监听必须使用捕获（第三个参数 `true`）或 `addEventListener` 的 `capture: true` 选项。这是实践中很容易踩的一个坑。

```mermaid
flowchart TD
    A[要校验一个字段] --> B{规则能用 HTML 属性表达吗?}
    B -->|能 必填 范围 长度 格式| C[写 required min max minlength pattern]
    C --> D[不写 JS 就有校验 提示由浏览器统一给出]
    B -->|不能 例如公司邮箱后缀| E[setCustomValidity 自定义错误]
    E --> F[注意 先清空旧消息 否则字段永远 invalid]
    B -->|需要跨字段或异步| G[submit 事件里手动判断]
    G --> H{整表通过吗?}
    H -->|否| I[querySelector :invalid 找第一个并 focus<br/>同时展示全部错误]
    H -->|是| J[FormData 提交 服务端再校验一遍]
    D --> K{要统一提示文案吗?}
    K -->|要| L[form 上加 novalidate<br/>自己读 validity 渲染提示]
    K -->|不要| M[用浏览器原生提示]
```

图解说明：

- 决策的第一原则是**能用原生属性就用原生**：不写代码就有校验，且体验与无障碍都由浏览器负责。
- `setCustomValidity()` 的最大坑是**不会自动清除**：再次校验前必须先设为空字符串，否则字段会一直 invalid。
- 统一提示文案时用 `novalidate` + 自己读 `validity` 各标志位渲染，但别忘了服务端仍然要重新校验。

## 九、富文本编辑

在网页里做“所见即所得”编辑器，历史上主要靠两条路：

- **元素可编辑**：给元素加 `contenteditable="true"`，用户就能直接在里面打字、粘贴格式；
- **文档可编辑**：把 `document.designMode` 设为 `"on"`，让整个文档可编辑（常见于内嵌 `iframe` 的编辑器）。

```html
<div id="editor" contenteditable="true">
  <p>在这里输入内容…</p>
</div>
```

```js
const editor = document.getElementById('editor');

editor.addEventListener('input', () => {
  console.log('当前 HTML：', editor.innerHTML);
});

// 读取内容与纯文本
const html = editor.innerHTML;
const text = editor.textContent;
console.log('纯文本长度：', text.length);
```

> 需要说明的是，早期实现富文本命令的 `document.execCommand()` **已被标准废弃**（虽然多数浏览器仍在兼容实现）。新项目应使用 Selection API 自行实现，或选用成熟的编辑器组件库，具体能力与兼容性以实际选型为准。

富文本编辑器最大的风险是**安全**：`innerHTML` 中可能带有脚本、事件属性（`onerror`、`onload`）、`javascript:` 链接。渲染用户输入的富文本前必须用成熟的净化（sanitize）库处理，只保留白名单标签与属性。

## 十、可用性与无障碍

表单是用户与系统之间最重要的交互界面，它的可用性直接影响转化率，而无障碍则决定残障用户、老年用户、使用读屏软件或纯键盘的用户能否完成任务。表单脚本做增强时，必须守住下面几条底线。

**永远让标签与控件正确关联。** 用 `<label for="id">` 显式关联，或把控件包在 `<label>` 内部。关联后点击标签会聚焦控件，读屏软件也能念出控件的名称。占位符（`placeholder`）不能替代标签——它一输入就消失，且对比度通常不达标。

**错误提示要可被感知，而不只是“有颜色”。** 只把边框变红对色觉障碍用户无效。应当在控件下方给出文字说明，并通过 `aria-describedby` 关联到该控件，同时把控件标记为 `aria-invalid="true"`。动态出现的提示建议放在 `aria-live` 区域或使用 `role="alert"`，这样读屏软件会自动播报。

**不要简单粗暴地禁用提交按钮。** 常见做法是“有错误就把按钮 disabled”，但这会让用户完全不知道还差什么。更友好的做法是保持按钮可用，提交时校验并把焦点移到第一个出错字段，同时展示全部错误。禁用态唯一的合理场景是“正在提交中”或“重复提交防护”，此时应配合文字说明。

**保留用户已输入的内容。** 校验失败时清空表单是最糟糕的体验之一。无论前端还是服务端返回错误，都应保留用户输入，只标出问题字段。

**必填项要提前可见。** 用可见的标记（星号或“必填”文字）并在表单开头说明标记含义，不要让用户提交后才知道哪些必填。

**减少输入负担。** 合理使用 `autocomplete`（让浏览器自动填充）、`inputmode`（在移动端唤起合适的键盘）、合适的 `type`（`email`、`tel`、`url`）；能用选择就不要让用户手打。

**键盘可达。** 自定义控件（级联下拉、日期选择器）必须支持 Tab 键进出、回车确认、Esc 关闭，并且焦点不要被脚本困住。原生控件天然满足这些要求，这也是“能用原生就用原生”的重要理由。

## 十一、框架时代的表单

在现代前端框架里，表单处理大致分两条路线：

- **受控组件**：表单值由组件状态驱动，每次输入都通过事件回写状态。优点是数据流清晰、校验与联动容易实现；缺点是每次按键都可能触发重渲染，输入频繁或表单庞大时需要注意性能优化。
- **非受控组件**：表单值由 DOM 自己持有，只在需要时通过引用读取（提交时一次读取）。优点是开销小、接近原生行为；缺点是校验与联动要手动处理。

实践中常见的折中是：**字段值用受控方式管理，但把校验与状态计算放在提交时或失焦时，而不是每次按键都做全表校验**；对大型表单，可以按字段拆分组件，避免一个字段变化导致整表重渲染。

校验规则的组织也值得提前设计：把校验逻辑写成纯函数（输入值 → 错误信息），与 UI 解耦，这样同一套规则既能在前端用，也能在测试里单独覆盖。不要把校验散落在事件回调里——那会变成无法复用的意大利面条代码。

## 十二、常见问题与注意事项

1. **`form.submit()` 不触发 submit 事件，也不校验**。做拦截提交时要用 `addEventListener('submit')`，AJAX 提交场景用 `requestSubmit()` 更安全。
2. **表单字段丢了**。依次检查：有没有 `name`、是不是 `disabled`、文件域和未选中的复选框/单选是否被排除。
3. **`change` 与 `input` 混淆**。文本框上 `change` 要失去焦点才触发，做实时提示要用 `input`。
4. **`invalid` 事件不冒泡**，需要在表单上用捕获阶段监听。
5. **`setCustomValidity` 不会自动清除**，再次校验前要先设为空字符串，否则字段永远是 invalid。
6. **`pattern` 是整串匹配**（默认隐含 `^...$`），写正则时不要再重复加锚点。
7. **`form.elements[name]` 可能返回集合**，同 name 的单选按钮组要按集合处理。
8. **`readOnly` 与 `disabled` 不一样**：前者不可改但会提交，后者不提交也不校验。
9. **前端校验不是安全边界**。`required`、`pattern`、JS 校验都可以被绕过，服务端必须重做校验。
10. **文件上传别信 `accept` 和前端大小判断**，服务端要校验类型、大小、数量。
11. **FormData 上传时不要手动设 `Content-Type`**，否则 boundary 丢失，服务端解析失败。
12. **序列化要编码**，手写 URL 编码时对键和值都要 `encodeURIComponent`。
13. **自动跳焦点/过滤输入会破坏原生体验**（粘贴、撤销、输入法组合），实现时要考虑 IME 组合态（`compositionstart`/`compositionend`）。
14. **HTML5 校验提示文案因浏览器而异**，需要统一文案时用 `novalidate` + 自定义渲染。

## 十三、小结

表单脚本的知识可以按“由外到内”梳理：

- **表单层**：`form` 元素、`submit`/`reset` 事件、`preventDefault()` 拦截提交、`form.elements` 访问字段；
- **字段共性**：`value`、`disabled`、`readOnly`、`type`、`name`，以及 `focus`/`blur`/`change`/`input` 事件；
- **具体控件**：文本框（`value`、`select()`、选区 API、字符限制）、选择框（`options`/`selectedIndex`/`add`/`remove`、级联）、单选与复选（以 `checked` 为准）、文件域（`files`、`FileReader`）；
- **数据出口**：`FormData`（首选，配合 `fetch`）与手写 URL 编码序列化；
- **校验体系**：HTML 约束属性 + Constraint Validation API（`checkValidity`、`validity`、`setCustomValidity`、`invalid` 事件）；
- **增强与风险**：富文本编辑（`contenteditable` / `designMode`）与内容净化。

一句话总结：**用原生能力解决能用原生解决的问题，用脚本补齐原生做不到的部分，并且永远假设用户输入不可信**。前端校验负责体验，服务端校验负责安全，两边都要做。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
