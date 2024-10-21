# Create a Hashed Password using the following python code 

```python
pip install bcrypt

import bcrypt

password = b"N51AdminUser"  # Replace with your actual password
hashed = bcrypt.hashpw(password, bcrypt.gensalt())
print(hashed.decode())
```

## Output : $2b$12$Og.Fm4PbR5V9lEPOo1KsgeMlfYqB.Auu2fWUcd1ZC90uychUlWb4C




