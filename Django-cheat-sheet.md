## Reset index sequence after table deletion
    python manage.py sqlsequencereset moderation | python manage.py dbshell

## generate secret key
```
from django.core.management.utils import get_random_secret_key 
SECRET_KEY = get_random_secret_key()
```