* case语句
```sql
declare
  v_color     varchar2(20);
  v_color_idx integer;
begin
  v_color_idx := 2;
  case v_color_idx
    when 1 then
      v_color := 'red';
    when 2 then
      v_color := 'white';
    when 3 then
      v_color := 'blue';
    else
      v_color := 'black';
  end case;
  dbms_output.put_line(v_color);
end;
```