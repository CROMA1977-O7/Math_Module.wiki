類別 CVectorReference 可以將對應精度的變數組成一個 nx1 的向量

`// 用 e0, e1 組成 向量 P0`

`double e0, e1;`

`CVectorReference2d P0(e0, e1);  // e0, e1 尚未初始化`

`// 對向量賦值 也會反饋到 e0, e1`

`P0.Set(5, 6);`