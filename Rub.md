Rub的功能是分配房间。

由客户端发起RubReq：

	<iq id="SgCMk-15" type="get" from="lucy@veil/myspark">
  	  <query xmlns="com.veil.rub"/>
	</iq>

服务器会返回：

	<iq type="result" id="SgCMk-15" to="lucy@veil/myspark">
  	  <query xmlns="com.veil.rub">
	    <room xmlns="">lucy</room>
	    <create xmlns="">true</create>
  	  </query>
	</iq>

room是字符串类型，代表着房间名；

create代表是新建一个房间，还是加入一个房间，如果为true，则是新建。

注意：

rub需要user的vcard中有"GENDER"属性，GENDER属性的值为"male"或者"female"。
