Function:
> `public static JSONArray RemoveJSONArray( JSONArray jarray,int pos) {`
> `JSONArray Njarray=new JSONArray();`
> `try{`
> `for(int i=0;i<jarray.length();i++){`
> `if(i!=pos)`
> `Njarray.put(jarray.get(i));`
> `}`
> `}catch (Exception e){e.printStackTrace();}`
> `return Njarray;`
> `}`

where we call it:
> `public void onClickStudentName(View v, TextView t) {`
> `..`
> `}`


how we call it:
> `studentAttendances = RemoveJSONArray(studentAttendances,i);`

fuente
> http://stackoverflow.com/questions/3639031/why-isnt-there-a-removeint-position-method-in-androids-jsonarray