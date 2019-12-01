Welcome to the bysy wiki!

## Personal usage

I assume there are multiple ways to use this and organize your data. And there are [plans](https://github.com/Godje/bysy/projects/2) to make the data columns open to customization. But for now I can only explain the way I use tool.

The entry schema is simple:
```
entry:
	s (sector): String, manual, required
	p (project): String, manual, required
	d (details): String, manual, required
	c (comments): String, manual, not required 
	s (start_date): Date, auto
	e (end_date): Date, auto
	i (id): Integer, auto
```

The ones that you actually care about the most, are the Sector, Project and Details

### Sector

Sector is the type of activity you are doing. For example, it could be Development, Design, Writing, etc.
So if you were working on a Project "Todo", You would either spend time Designing it, or Developing it, and that is what you define here.

### Project

Project is the actual subject of your busyness. Just as a Project can have multiple Sectors, different Project can have the same Sector. Let's say you had three entries:

```
Develop | Todo | Fixing bug #13
Design  | Todo | Icons
Develop | Notes app | Synchronization
```

### Detail

edit later.

##### welp, its coming later