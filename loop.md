* Loop
```SQL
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