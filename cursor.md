* sys_refcursor
```sql
declare
  v_cursor sys_refcursor;
  v_record emp%rowtype;
begin
  open v_cursor for select * from emp;
  loop
    fetch v_cursor into v_record;
    exit when v_cursor%notfound;
    dbms_output.put_line(v_record.ename || '|' || v_record.job);
  end loop;
  close v_cursor;
end;
```
* ref cursor
```sql
declare
  type my_cursor is ref cursor;
  v_cursor my_cursor;
  v_record emp%rowtype;
begin
  open v_cursor for select * from emp;
  loop
    fetch v_cursor into v_record;
    exit when v_cursor%notfound;
    dbms_output.put_line(v_record.ename || '|' || v_record.job);
  end loop;
  close v_cursor;
end;
```