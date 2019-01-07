* loop
```sql
declare
  v_index integer := 1;
begin
  loop
    v_index := v_index + 1;
    dbms_output.put_line('index:' || v_index);
    exit when v_index > 10;
  end loop;
end;
```
* for loop
```sql
declare
begin
  for v_index in 1 .. 10 loop
    dbms_output.put_line('index:' || v_index);
  end loop;
end;
```
* while loop
```sql
declare
  v_index integer := 1;
begin
  while v_index < 10 loop
    v_index := v_index + 1;
    dbms_output.put_line('index:' || v_index);
  end loop;
end;
```