[![Archive - simple and detailed mode](https://img.youtube.com/vi/wTZXuY0oKPc/0.jpg)](https://www.youtube.com/watch?v=wTZXuY0oKPc)

Now you can also add a short comment that will be displayed in "detailed" mode. To see details you can either click on a date you're interested in or click an icon in bottom left corner that will expand all the entries. You can also collapse them all using another icon.

Oh, and when you have more entries and you open the app, the ListView will automatically scroll to the bottom, so you'll see the most recent entries first.

Links:
* [animated expanding ListView items](http://blog.udinic.com/2011/09/03/expanding-listview-items/)
* expanding them all - [my question](http://stackoverflow.com/questions/42454560/expand-all-list-items-in-custom-listview-android) on StackOverflow
* Listview - scroll to the end of the list after updating the list - [click](http://stackoverflow.com/a/4294319/7445795).

```    
<ListView
   ...
   android:transcriptMode="alwaysScroll"
   android:stackFromBottom="true" />
