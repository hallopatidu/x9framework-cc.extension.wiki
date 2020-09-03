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


`
    const X9Component = require("X9Com");
    cc.Class({
    extends: X9Component,

    properties:{
        content: cc.Label,
    },

    start(){
        // dung start hoac dung onLoad, start() sẽ gọi sau onLoad
        // Khai báo các thứ khởi tạo vao đây
    },

    onLoad () {
        this._super();
        this.content.string = 'AAAAAAAAAAAAAa'
        // Thích dùng onLoad thì phải có this._super()
        // Khai báo các thứ khởi tạo vao đây
    },    

    allowCommandTypes(){
        // Liệt kê các thể loại command vào đây
        // Mảng các string này chính là 'type' của command gửi đi khi gọi this.cmd(dataObject, type)
        return [HomeCommand.CLICK_BUTTON, HomeCommand.SHOW_POPUP];
    },

    onUpdateState(){        
        cc.log( '[Update State Data] ' + this.constructor.name + '::' + this.getState().msg);
        
    },

    onUpdateView(done){
        cc.log( '<Update View> ' + this.constructor.name + '::' + this.getState().msg);
        this.content.string = this.getState().msg;
        if(done){
            done();
        }
    }
    // update (dt) {        
    // },
});
`