![CRC Cards](https://raw.githubusercontent.com/sxsx1xsxs/Time2Meeting/6307513f5a1c7c0e972c50d3fba2e6cda9819062/wiki_files/images/CRC_Card.jpg)

![Class Diagram](https://raw.githubusercontent.com/sxsx1xsxs/Time2Meeting/6307513f5a1c7c0e972c50d3fba2e6cda9819062/wiki_files/images/Class_Diagram.jpg)

Class ​diagrams:
According to the above CRC cards, we create these diagrams. There are mainly 3
associations among these classes. Each user can attend several events, users can
input multiple timeslots for each event and each event can have several timeslots.

Data Models: 
There are in total three classes in the model file, which including the Events class; User
class and Timeslot Class. Each class has its own attributes and according to the needs.

  ~~~~ 
class Profile(models.Model):
    user = models.OneToOneField(User, unique=True, null=False, db_index=True)
    bio = models.TextField(max_length=500, blank=True)
    location = models.CharField(max_length=30, blank=True)
    birth_date = models.DateField(null=True, blank=True)

class Events(models.Model):
    event_name = models.CharField(max_length=300, blank=False)
    create_time = models.DateTimeField(default=datetime.datetime.now)
    time_range_start = models.DateTimeField(blank=False)
    time_range_end = models.DateTimeField()
    final_time_start = models.DateTimeField(null=True, blank=True)
    final_time_end = models.DateTimeField(null=True, blank=True)
    deadline = models.DateTimeField()
    duration = models.DurationField()
    status = models.CharField(max_length=10, default='Available')
    info = models.TextField(null=True, blank=True)

    def __str__(self):
        return self.event_name

class EventUser(models.Model):
    event = models.ForeignKey(Events, on_delete=models.CASCADE)
    user = models.ForeignKey(User, null=True)

    class Meta:
        unique_together = ("event", "user")

    USER_ROLE = (
        ('o', 'Organizer'),
        ('p', 'Participant'),
    )
    role = models.CharField(max_length=1, choices=USER_ROLE, default='p')

class TimeSlots(models.Model):
    event = models.ForeignKey(Events, on_delete=models.CASCADE)
    user = models.ForeignKey(User, null=True)
    time_slot_start = models.DateTimeField()

    class Meta:
        unique_together = ("event", "user", "time_slot_start")

class Invitation(models.Model):
    email = models.EmailField(max_length=254)
    event = models.ForeignKey(Events)
    inviter = models.ForeignKey(User, null=True, blank=True, on_delete=models.CASCADE)
    key = models.CharField(max_length=64, unique=True)
    created = models.DateTimeField(default=datetime.datetime.now)
    confirmed = models.BooleanField(default=False)

    @classmethod
    def create(cls, event, mail_list, inviter=None):
        insert_list = []
        for mail in mail_list:
            key = get_random_string(64).lower()
            insert_list.append(Invitation(email=mail, event=event, key=key, inviter=inviter))
        instances = cls.objects.bulk_create(insert_list)
        return instances