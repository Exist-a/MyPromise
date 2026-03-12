# 手写Promise

## 一、Promise 构造器

核心：Promise 是一个构造函数，用于封装异步操作，接收一个 executor 执行器函数作为参数，executor 立即执行，接收两个参数（resolve、reject）。

关键要点：

- Promise 实例有三种状态：pending（等待态）、fulfilled（成功态）、rejected（失败态），状态一旦改变不可逆转

- executor 函数内执行异步操作，成功时调用 resolve，失败时调用 reject

```js
// 手写Promise构造器核心代码（预留空白）
function Promise(executor) {
  // 补充状态、结果等初始值
  // 补充resolve、reject函数定义
  try {
    executor(resolve, reject);
  } catch (err) {
    reject(err);
  }
}
```

## 二、resolve 与 reject 方法

核心：resolve 和 reject 是 Promise 实例内部的方法，用于改变实例状态、设置成功/失败结果，并触发对应回调。

关键要点：

- resolve：将状态从 pending 改为 fulfilled，接收成功结果作为参数，结果会传递给后续 then 回调

- reject：将状态从 pending 改为 rejected，接收失败原因作为参数，原因会传递给后续 catch 回调

- 状态不可逆：一旦改为 fulfilled 或 rejected，再调用 resolve/reject 无效

```js
// resolve 方法（原型/实例内，预留空白）
function resolve(value) {
  // 补充状态判断、结果赋值、回调触发逻辑
}

// reject 方法（原型/实例内，预留空白）
function reject(reason) {
  // 补充状态判断、原因赋值、回调触发逻辑
}
```

## 三、then 方法

核心：Promise 原型上的方法，用于注册成功/失败回调，返回一个新的 Promise 实例，实现链式调用。

关键要点：

- 接收两个可选参数：onFulfilled（成功回调，接收 resolve 传递的结果）、onRejected（失败回调，接收 reject 传递的原因）

- then 回调是异步执行的

- 返回新 Promise，回调函数的返回值会作为新 Promise 的 resolve 结果，抛出错误会作为新 Promise 的 reject 原因

```js
// then 方法（原型上，预留空白）
Promise.prototype.then = function (onFulfilled, onRejected) {
  // 补充参数默认值（防止未传回调）
  // 补充状态判断：pending时缓存回调，fulfilled/rejected时直接执行回调
  // 补充新Promise返回逻辑，实现链式调用
  return new Promise((resolve, reject) => {
    // 补充回调执行、结果处理逻辑
  });
};
```

## 四、catch 方法

核心：Promise 原型上的方法，用于注册失败回调，本质是 then 方法的语法糖（then(null, onRejected)）。

关键要点：

- 接收一个参数：onRejected（失败回调，接收 reject 传递的原因或 then 回调抛出的错误）

- 可捕获前面所有链式调用中的错误，包括 Promise 构造器、then 回调中的错误

```js
// catch 方法（原型上，预留空白）
Promise.prototype.catch = function (onRejected) {
  // 补充本质逻辑：调用then方法，第一个参数传null
};
```

## 五、finally 方法

核心：Promise 原型上的方法，无论 Promise 成功还是失败，都会执行的回调，返回一个新的 Promise。

关键要点：

- 接收一个参数：onFinally（回调函数，无参数，不关心 Promise 结果）

- 不会改变原 Promise 的状态和结果，原结果会传递给后续 then/catch

```js
// finally 方法（原型上，预留空白）
Promise.prototype.finally = function (onFinally) {
  // 补充逻辑：利用then方法，无论成功失败都执行onFinally，传递原结果
  return this.then(
    (value) => {
      // 补充onFinally执行，返回原value
    },
    (reason) => {
      // 补充onFinally执行，抛出原reason
    },
  );
};
```

## 六、Promise.all 方法

核心：Promise 静态方法，接收一个可迭代对象（如数组），等待所有 Promise 都成功，才返回成功结果数组；只要有一个失败，立即返回该失败原因。

关键要点：

- 参数：可迭代对象，每个元素是 Promise 实例（非 Promise 会被包装成成功的 Promise）

- 返回值：新 Promise，成功结果数组的顺序与参数中 Promise 的顺序一致

- 失败特性：“失败快速返回”，只要有一个 Promise 失败，立即触发新 Promise 的 reject

```js
// Promise.all 方法（静态方法，预留空白）
Promise.all = function (promises) {
  // 补充参数处理、结果数组、计数器逻辑
  return new Promise((resolve, reject) => {
    // 补充循环遍历promises，监听每个Promise的状态
    // 所有成功：resolve结果数组；任一失败：reject失败原因
  });
};
```

## 七、Promise.race 方法

核心：Promise 静态方法，接收一个可迭代对象，返回一个新 Promise，状态和结果由第一个改变状态的 Promise 决定（无论成功还是失败）。

关键要点：

- 参数：可迭代对象，每个元素是 Promise 实例（非 Promise 会被包装成成功的 Promise）

- “竞速”特性：谁先改变状态（成功/失败），新 Promise 就跟着变成对应状态，返回对应结果

```js
// Promise.race 方法（静态方法，预留空白）
Promise.race = function (promises) {
  return new Promise((resolve, reject) => {
    // 补充循环遍历promises，监听每个Promise的状态
    // 第一个改变状态的Promise，直接调用resolve/reject
  });
};
```
