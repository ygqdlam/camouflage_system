# camouflage_system

## 打包npm 并修改路由
需要将前端的index.js修改：
``` bash
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css'; 
import { BrowserRouter } from 'react-router-dom'; // 添加这行导入语句

import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <BrowserRouter basename="/samv2">  // 添加这行
    <App />
    </BrowserRouter> // 添加这行
  </React.StrictMode>
);
```

此外前端的package.json,添加这句话：
``` bash
"homepage": "/samv2",
```
