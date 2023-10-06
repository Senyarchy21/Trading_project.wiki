# Comments

This module allows to separate code on different parts so you can write comments to each and check their execution time.

> Class variables

```python
    count = 0
    start_time = datetime.now()
    actual_datetime_1 = start_time
    actual_datetime_2 = start_time
```

> Initial method recieves comment

```python
    def __init__(self, comment: str = '') -> None:
        self.comment = comment
```

> The first method, that writes when program started and the first comment

```python
    def print_first_time(self) -> None:
        print(f'\nВремя начала работы скрипта: {Comment.start_time}')

        Comment.counter()

        print(Comment.count, '. ', self.comment, sep='')
```

> Main method, that writes execution time between this method and the previous one and writes comment

```python
    def print_time(self) -> None:
        Comment.counter()

        if Comment.count > 2:
            print(' ' * (len(str(Comment.count - 1)) + 2), '-Выполнено за: ',
                  Comment.actual_datetime_2 - Comment.actual_datetime_1, sep='')
        elif Comment.count == 2:
            print(' ' * (len(str(Comment.count - 1)) + 2),
                  '-Выполнено за: ', datetime.now() - Comment.start_time, sep='')

        print(Comment.count, '. ', self.comment, sep='')
```

> Final method, that writes execution time of the whole program and prints time when it finished

```python
    def print_final_time(self) -> None:
        Comment.counter()

        print(' ' * (len(str(Comment.count - 1)) + 2), '-Выполнено за: ',
              Comment.actual_datetime_2 - Comment.actual_datetime_1, sep='')
        print(f'Время окончания работы скрипта: {Comment.actual_datetime_2}')
        print(
            f'Итоговое время работы скрипта: {Comment.actual_datetime_2 - Comment.start_time}\n')
```