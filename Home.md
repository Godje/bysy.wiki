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

Detail is the a more detailed description as to what exactly you're doing within the project, within the given sector. It is, just as `Project` and `Sector` are, a categorical value. Meaning that it is meant to be repeated, or re-used.

Using the example that was used previously for the Project. `Fixing bug #13` can take more than one session. Or designing Icons can take more than one session to make. You can freely repeat those values, since they are categorical, and are meant to be re-used.

### Comments

Comments are free-to-use optional values. They are the fourth argument in the `start` command. I included them solely for internal noting. The comments are specific to each session, are not displayed in the `list` command. 

```
Develop | Todo | Fixing bug #13 | Creating a separate module for the component
Develop | Todo | Fixing bug #13 | Removing merge conflicts before PR
```