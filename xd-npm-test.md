Welcome to the commonnpm wiki!
# 说明：
1. 【功能描述】可钻取的交叉表组件，行列均可实现钻取功能。
2. 【功能描述】可钻取的交叉表组件，行列均可实现钻取功能。
# 安装方法
`Installing：
npm install --save vue-table-pagination

Import：
import Vue from 'vue';
import VueTablePagination from 'vue-table-pagination';
Vue.use(VueTablePagination);
`
# 使用示例
`import Table from 'rc-table';
 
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
`

# API文档
Name	Type	Default	Description
id	String		div唯一标识
name	String		div 名称
scroll	Boolean	False	是否显示滚动条

# 更新记录
更新日期：2019-10-18
更新版本：v1.2.3
更新记录：新增div滚动条选项
不在支持版本：v1.1.0之前的版本不支持此次更新
