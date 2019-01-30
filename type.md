```sql
declare
type type_map is table of varchar2(20) index by binary_integer;
type type_tab is table of varchar2(30);
type type_arr is varray(5) of varchar2(50); 
v_map type_map;
v_tab type_tab := type_tab();
v_arr type_arr := type_arr();
begin
 dbms_output.put_line(v_map.count);
 dbms_output.put_line(v_tab.count);
 dbms_output.put_line(v_arr.count);
end;
```