1. 객체 활용 형식
~~~
EX)

const customer = {
    data: {
        
    },

    initData: function(data) {
        if (data !== undefined) {
            this.data = {...this.data, ...data}; // this = customer 객체
        }
        return this;
    }
    
}

customer.initData(); // data 미입력
/*
	{
		data: {},
		initData: f ()
	}
*/

customer.data; // {}

customer.initData({name: "이름1", age:31, address: "주소1"}); // data 입력
/*
	{
		data: {
			"name": "이름1",
			"age": 31,
			"address": "주소1"
		},
		initData: f ()
	}
*/

customer.data;
{
    "name": "이름1",
    "age": 31,
    "address": "주소1"
}
~~~

2. prototype 활용 형식
~~~
EX) 

let customer = function() {
    /*
    this.wrapId = $('#wrap-id');
    this.url = {
        save: this.wrapId.data('saveUrl'),
        delete: this.wrapId.data('deleteUrl'),
        data: this.wrapId.data('dataUrl')
    }
    */
    this.initEvent();
    this.initData();
}

customer.prototype = {
    initEvent: function() {
        // 이벤트 바인딩
    },
    initData: function() {
        // 초기 데이터
        this.data = {
            name: "이름1", 
            age:31, 
            address: "주소1"
        }
    }
}

new customer(); // { data: {name: "이름1", age:31, address: "주소1"} }
~~~