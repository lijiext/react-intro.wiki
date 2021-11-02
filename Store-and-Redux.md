# 本节学习如何在 React 中使用数据管理框架 redux

## 使用 Redux 的步骤
### 安装
`npm install react-redux --save`
### 目录初始化
首先需要新建 index.js，引入 createStore 创建 store 并导出
```javascript
// create file ./src/store/index.js
import { createStore } from "redux";
import reducer from './reducer'

const store = createStore(reducer);

export default store;
```
创建 reducer.js
```javascript
const defaultState = {
    inputValue: '',
    list: []
}
export default (state = defaultState, action) => {
    return state;
}
```
### 安装 Chrome 浏览器插件 Redux develop tools
[Redux dev tools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)
修改 store/index.js
```javascript
    const store = createStore(
      reducer,
      window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
    );
```
### 使用 action 告知 store 需要修改内容
```javascript
      const action = {
        type: 'CHANGE INPUT VALUE',
        value: e.target.value
      };
      store.dispatch(action);
```
### store 告知 reducer 处理数据
```javascript
export default (state = defaultState, action) => {
    if (action.type === 'CHANGE INPUT VALUE') {
        // 深拷贝，不修改原来的数据，固定写法
        const newState = JSON.parse(JSON.stringify(state));
        newState.inputValue = action.value;
        return newState;
    }
    return state;
}
```
### 组件订阅 store 的更新
```javascript
componentDidMount() {
    // store 发生变化，执行此函数
    store.subscribe(this.handleStoreChange);
  };
```
### 执行 handleStoreChange 方法
```javascript
handleStoreChange() {
      console.log('Store Changed!!!');
      // 获取 store 中的最新数据，并更新组件的状态
      this.setState(store.getState());
    };
```
### 视图成功更新