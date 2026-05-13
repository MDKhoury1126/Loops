# Loops
```python
while True:
    ip = input('input number (or type done): ')
    if ip.lower() == 'done':
        break

    nm = int(ip.strip())
    if nm % 2 == 1:
        print('Wierd')
    elif nm % 2 == 0 and nm >= 2 and nm <= 5:
        print('Not Wierd')
    elif nm % 2 == 0 and nm >= 6 and nm <= 20:
        print('Wierd')
    elif nm % 2 == 0 and nm > 20:
        print('Not Wierd')
```
