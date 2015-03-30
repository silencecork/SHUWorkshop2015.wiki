##ListView與Adapter
首先你必須要知道，ListView是一列一列組成的
而在談到客製化ListView前，你都會看到以下的程式碼
<code>

		public class  MainActivity {
			public void onCreate(Bundle savedInstance) {
				super.onCreate(savedInstance);
				ListView listview = (ListView) findViewById(R.id.list);
				ArrayAdapter adapter = new ArrayAdapter(....);
				listview.setAdapter(adapter);
			}
		}

</code>
重點就在於`listview.setAdapter()`了
<br>其實ListView呈現時一列一列要長甚麼樣子，都是由Adapter負責組成的，而ListView只負責呈現</br>
<br>所以我們的著眼點將在Adapter上</br>
<br><P.S. Adapter是一個軟體的Desgin Pattern，有興趣想了解的可以參考[Wiki Adapter](http://en.wikipedia.org/wiki/Adapter_pattern)<br>

##準備資料


##Adapter如何告訴ListView要怎麼呈現？
一般要客製化ListView，自己寫Adapter可以從繼承`BaseAdapter`開始
