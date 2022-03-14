`Events` is like multicast [delegates](./Delegates) in public. This script create an event that can be call by other classes (public and static).
```C#
using UnityEngine;
using System.Collections;

public class EventManager : MonoBehaviour
{
	// Create template for delegate, which contain no parameter and return of void.
	public delegate void ClickAction();
	
	// Create an event that call the created delegate.
	public static event ClickAction OnClicked;
	
	void OnGUI()
	{
		if(GUI.Button(new Rect(Screen.width / 2 - 50, 5, 100, 30), "Click"))
		{
			if(OnClicked != null)
				OnClicked();
		}
	}
}
```
These following 2 scripts subcribe to the created event, so when the button is clicked, the subscribed functions will be called.
```C#
using UnityEngine;
using System.Collections;

public class TeleportScript : MonoBehaviour
{
	void OnEnable()
	{
		EventManager.OnClicked += Teleport;
	}
	
	void OnDisable()
	{
		EventManager.OnClicked -= Teleport;
	}
	
	void Teleport()
	{
		Vector3 pos = transform.position;
		pos.y = Random.Range(1.0f, 3.0f);
		transform.position = pos;
	}
}
```
```C#
using UnityEngine;
using System.Collections;

public class TurnColorScript : MonoBehaviour
{
	void OnEnable()
	{
		EventManager.OnClicked += TurnColor;
	}
	
	void OnDisable()
	{
		EventManager.OnClicked -= TurnColor;
	}
	
	void TurnColor()
	{
		Color col = new Color(Random.value, Random.value, Random.value);
		renderer.material.color = col;
	}
}
```

Credits: [Unity Learn](https://learn.unity.com) - [Events](https://learn.unity.com/tutorial/events-uh)