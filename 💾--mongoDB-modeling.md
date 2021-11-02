### case 1

```
User {
	_id: ObjectId,
	name: String,
	email: String,
	password: String,
	create_at: Date,
	update_at: Date,
	last_login: Date
}

Post {
	_id: ObjectId,
	category: String,
	title: String,
	content: String,
	author: String,
	view : {
		count: Number,
		user_ids: [1, 2, 3, ... ]
	}

	create_at: Date,
	update_at: Date,
	count_comments: Number,

	comments: [{
		_id: Number,
		content: String,
		author: String,
		create_at: Date,
		update_at: Date,

		re-comments: [{
			_id: Number,
			content: String,
			author: String,
			create_at: Date,
			update_at: Date,
			},
			{
			_id: Number,
			content: String,
			author: String,
			create_at: Date,
			update_at: Date,
			}],
			...
		},
		{
		_id: Number,
		content: String,
		author: String,
		create_at: Date,
		update_at: Date,
		}],
		...
	}
```

### case 2

![image (3)](https://user-images.githubusercontent.com/60090391/139943996-6a94ee74-4220-420c-ad1a-b19c7caf906d.png)
