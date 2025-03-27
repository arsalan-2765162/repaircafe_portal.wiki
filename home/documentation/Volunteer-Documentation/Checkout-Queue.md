### Overview
The checkout queue is the second queue volunteers can access. It simply allows volunteers to confirm the checkout process of a repair ticket after it has been seen by a repairer.

#### Template Structure
Much like `waiting_list.html`, `checkout_queue.html` inherits from `navbar.html`, imports static files and sets its title.

#### Content Block
The content of `checkout_queue.html` is almost identical to that of `waiting_list.html`, with two exceptions:

- The checkout queue has only a single button to confirm the checkout of a ticket; it cannot delete or edit tickets.
- The tickets that appear in this queue are always marked as complete or incomplete. 

The tickets displayed in the checkout queue can be seen in the `checkout_queue` view in `views.py`:

```python
queue = Queue.objects.get(name="Checkout Queue")
        ticket_list = Ticket.objects.filter(isCheckedOut=False,
                                            queue=queue,
                                            repairStatus__in=['COMPLETED', 'INCOMPLETE']).order_by('position')
```


The functionality for checking out the ticket can be seen in `Ticket.checkout` in `models.py`, which is called when the checkout button is pressed:
```
def checkout(self):
        if self.repairStatus == 'COMPLETED' or 'INCOMPLETE':
            self.isCheckedOut = True
            self.save()
            self.decrement_positions(self.queue, self.position)
        else:
            raise ValueError("Ticket cannot be checked out as it is not complete or incomplete.")
```