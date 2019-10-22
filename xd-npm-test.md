# 说明：
1. 【功能描述】可钻取的交叉表组件，行列均可实现钻取功能。
2. 【功能描述】可钻取的交叉表组件，行列均可实现钻取功能。
# 安装方法
## Installing：
`npm install --save xd-table-cross`
## Import：
```import Vue from 'vue';
import XdTableCross from 'xd-table-cross';
Vue.use(XdTableCross);
```

# 使用示例
```import Table from 'xd-cross-table';
const columns = [{
  title: 'Name', dataIndex: 'name', key:'name', width: 100,
}, {
  title: 'Age', dataIndex: 'age', key:'age', width: 100,
}, {
  title: 'Address', dataIndex: 'address', key:'address', width: 200,
}, {
  title: 'Operations', dataIndex: '', key:'operations', render: () => <a href="#">Delete</a>,
}];
const data = [
  { name: 'Jack', age: 28, address: 'some where', key:'1' },
  { name: 'Rose', age: 36, address: 'some where', key:'2' },
];
React.render(<Table columns={columns} data={data} />, mountNode);
```

# API文档
Name|Type|Default|Description
-|-|-|-
id|String||crossTable唯一标识
name|String||crossTable名称
drillable|Boolean|False|是否可钻取

# 更新记录
## v1.2.3
* 更新日期：2019-10-18
* 更新记录：新增交叉表可钻取机制
* 不在支持版本：v1.1.0之前的版本不支持此次更新
