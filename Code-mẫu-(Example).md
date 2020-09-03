## Tạo mới một X9 Component
Cách sử dụng đơn giản của một X9 Component là kế thừa X9Com class.
overide 2 method : allowCommandTypes() và onUpdateView()
Kéo thả component vừa tạo vào node trong cocos creator editor.

Trong đó:

**allowCommandTypes()**:  
Trả về một mảng String các nhãn của dữ liệu được gửi đi qua this.cmd(data, lable).
Chỉ cs dữ liệu có gán nhãn được liệt kê trong mảng mới đi tiếp để xử lý sang onUpdateView.

**onUpdateView()**
Cập nhật trạng thái các giao diện. Thường là lấy dữ liệu từ State Data qua hàm this.getState() cập nhật tương ứng vào từng field vào hiển thị trên view. Hoặc có thể dùng this.getStateType() trả về nhãn hiện thời của data vừa nhận được để cập nhật từng phần trong giao diện thay vì cập nhật toàn bộ.


***
const X9Component = require('X9Com');

cc.Class({
    extends: X9Component,

    properties:{
        content: cc.Label,
    }, 

    allowCommandTypes(){
        // Liệt kê các thể loại command vào đây
        // Mảng các string này chính là 'type' của command gửi đi khi gọi this.cmd(dataObject, type)
        return [HomeCommand.SHOW_POPUP];
    },

    onUpdateView(done){
        cc.log( '<Update View> ' + this.constructor.name + '::' + this.getState().msg);
        this.content.string = this.getState().msg;
        if(done){
            done();
        }
    }

});

Tham chiếu tới các X9 Components
Override hàm onLoad mặc định của Cocos Creator hoặc sử dụng hàm start(). 
* Hàm use sử dụng cùng lúc cho các tình huống 
* Sử dụng để tạo ra các X9 Command hoặc X9 Component
* Sử dụng để tham chiếu các Command hoặc Component có sẵn.
* Hàm use đảm bảo chỉ có 01 loại Command Class duy nhất được tạo trên cùng một node chứa logic.
* Các X9 component được tham chiếu qua this.use luôn được ưu tiên cập nhật payload trước.
* Các componet được 'use' trong code sẽ được ưu tiên dispatch trước component được gán trên creator.
* Tên của x9 component là duy nhất khi sử dụng. Mỗi Class name chỉ tương ứng với một component.
* Các lần sử dụng use(...) sau sẽ nhanh hơn vì được cached.
* Hàm use chỉ tìm kiếm các component trong cùng node. Riêng với node được tạo từ prefab sẽ tìm kiếm toàn bộ node trong prefab.

onLoad () {
        this._super();
        // khai bao cac thuoc tinh
        // this.applyStateDeepComparing(true) // Set true khi muôn chặn toàn bộ các data giống nhau gửi đến component.
        this.use('Comp3');
        this.use('Comp1');
        this.comp2 = this.use('Comp2');  // Có thể đặt tham chiếu, xong nhớ set 'this.comp2 = null' khi destroy hoặc onDestroy
        // var newNode = cc.instantiate(this.popup);
        cc.log('=====================')
        
        // Sử dụng với prefab
        this.popupNode = cc.instantiate(this.popup);
        this.popupComp = this.use('PopupComp', this.popupNode);
},  
