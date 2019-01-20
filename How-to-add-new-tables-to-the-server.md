If you need to manually add a table to the database:

```
~/UndyingKingdoms (master)$ python3.6 manage.py shell
In [1]: from undyingkingdoms import app, db
In [2]: from undyingkingdoms.models.chatroom import Chatroom
In [3]: app.config['SQLALCHEMY_DATABASE_URI'] = app.config["SERVER_DATABASE_URI"]
In [3]: with app.app_context():
   ...:   Chatroom.__table__.create(db.engine, checkfirst=True)
```
You won't need to update the database URI in the future as I have a patch for the config file.
I think. I'll leave it here just in case.

You can drop tables using .drop() instead.

Alternatively you can manually edit the SQL:

```
~/UndyingKingdoms (master)$ python3.6 manage.py shell
In [1]: from sqlalchemy.schema import CreateTable
In [2]: from undyingkingdoms.models.chatroom import Chatroom
In [3]: print(CreateTable(Chatroom.__table__))
CREATE TABLE chatroom (
        id INTEGER NOT NULL, 
        time_created DATETIME, 
        time_modified DATETIME, 
        kingdom_id INTEGER, 
        user_id INTEGER, 
        content VARCHAR(512), 
        CONSTRAINT pk_chatroom PRIMARY KEY (id)
)

# if you mess up you can fix it with this:
# Note that the generated SQL didn't include the auto_increment quality for some reason.

ALTER TABLE chatroom MODIFY COLUMN id INT auto_increment not null;
```

You copy this code into the MySQL server command line and run it directly.