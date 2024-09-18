Question 1:  By default are django signals executed synchronously or asynchronously?

import time
from django.db.models.signals import post_save
from django.dispatch import receiver
from myapp.models import MyModel

@receiver(post_save, sender=MyModel)
def my_handler(sender, **kwargs):
    print("Signal received")
    time.sleep(5)  # Simulate a time-consuming task
    print("Handler completed")

# When you save an instance of MyModel, the print statements and delay
# will happen immediately, proving that the signal is handled synchronously.
instance = MyModel.objects.create()

Question 2: Do django signals run in the same thread as the caller?

import threading
from django.db.models.signals import post_save
from django.dispatch import receiver
from myapp.models import MyModel

@receiver(post_save, sender=MyModel)
def my_handler(sender, **kwargs):
    print(f"Signal handler running in thread: {threading.current_thread().name}")

# Save an instance of MyModel and print the current thread
print(f"Caller running in thread: {threading.current_thread().name}")
instance = MyModel.objects.create()

Question 3: By default do django signals run in the same database transaction as the caller?

from django.db import transaction
from django.db.models.signals import post_save
from django.dispatch import receiver
from myapp.models import MyModel

@receiver(post_save, sender=MyModel)
def my_handler(sender, **kwargs):
    print("Signal handler executed")

# Wrap in a transaction
try:
    with transaction.atomic():
        # This will send the post_save signal
        instance = MyModel.objects.create()
        # Raise an exception to roll back the transaction
        raise Exception("Rolling back transaction")
except Exception as e:
    print(e)

# If the transaction is rolled back, the "Signal handler executed" print
# statement won't appear.

#custom classes;
class Rectangle:
    def __init__(self, length: int, width: int):
        self.length = length
        self.width = width

    def __iter__(self):
        # First yield the length in the desired format
        yield {'length': self.length}
        # Then yield the width in the desired format
        yield {'width': self.width}

# Usage example
rectangle = Rectangle(10, 20)
for dimension in rectangle:
    print(dimension)


