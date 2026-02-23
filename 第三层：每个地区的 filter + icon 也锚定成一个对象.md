# 第三层：每个地区的 filter + icon 也锚定成一个对象
hk: &hk { filter: "^(?=.*(🇭🇰|港|HK|Hong))(?!.*(回国|剩余|到期|客服)).*$", icon: "https://example.com/hk.svg" }
sg: &sg { filter: "^(?=.*(🇸🇬|新|SG|Singapore))(?!.*(回国|剩余|到期|客服)).*$", icon: "https://example.com/sg.svg" }
jp: &jp { filter: "^(?=.*(🇯🇵|日|JP|Japan))(?!.*(回国|剩余|到期|客服)).*$", icon: "https://example.com/jp.svg" }
