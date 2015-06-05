Function:
public static JSONArray RemoveJSONArray( JSONArray jarray,int pos) {
     JSONArray Njarray=new JSONArray();
     try{
          for(int i=0;i<jarray.length();i++){
             if(i!=pos)
                 Njarray.put(jarray.get(i));
         }
     }catch (Exception e){e.printStackTrace();}
     return Njarray;
}

where we call it:
public void onClickStudentName(View v, TextView t) {
..
line 150
..
}


how we call it:
RemoveJSONArray(studentAttendances,i);