**Crear a la mascota:**
```python
url="/pet/create" (get)
"""
	:INPUTS:
		none
	:OUTPUT:
		Json:
			{
			pet_name: String,
			health:Integer,
			mood: Integer,
			hunger:Integer,
			physical: Integer,

			}
"""
```


**Alimentar a la mascota:**
```python
url="/pet/feed" (POST)
"""
	:INPUTS:
		Json:
		{'name':string,
		'food_value': Selection ['bg','md','sm'],
		'mood':Integer,
		}
	:OUTPUT:
		Json:
			{
			result: Selection ['success','failure'],
			msj: String,
			hunger_mod: Integer,
			mood_mod: Integer
			}
"""
```

**Jugar con la mascota:**
```python
url="/pet/play" (POST)
"""
	:INPUTS:
		Json:
		{'name':string,
		'play_with': Selection ['ball','hide','draw'],
		'mood':Integer,
		'hunger':Integer,
		}
	:OUTPUT:
		Json:
			{
			result: Selection ['success','failure'],
			msj: String,
			hunger_mod: Integer,
			mood_mod: Integer,
			physical_mod: Integer,
			}
"""
```
**Entrenar a la mascota:**
```python
url="/pet/train" (POST)
"""
	:INPUTS:
		Json:
		{'name':string,
		'train_tier': Selection ['lw','md','st'],
		'mood':Integer,
		'hunger':Integer
		}
	:OUTPUT:
		Json:
			{
			result: Selection ['success','failure'],
			msj: String,
			hunger_mod: Integer,
			mood_mod: Integer,
			physical_mod: Integer,
			}
"""
```
**Acariciar a la mascota:**
```python
url="/pet/pet" (POST)
"""
	:INPUTS:
		Json:
		{'name':string,
		'mood':Integer,
		}
	:OUTPUT:
		Json:
			{
			result: Selection ['success','failure'],
			msj: String,
			mood_mod: Integer,
			}
"""
```
**Regañar a la mascota:**
```python
url="/pet/scold" (POST)
"""
	:INPUTS:
		Json:
		{'name':string,
		'mood':Integer,
		}
	:OUTPUT:
		Json:
			{
			result: Selection ['success','failure'],
			msj: String,
			mood_mod: Integer,
			}
"""
```
**Enviar a descansar a la mascota:**
```python
url="/pet/rest" (get)
"""
	:INPUTS:
		none
	:OUTPUT:
		Json:
			{
			rest_time: Float (minutes)
			msj: String,
			mood_mod: Integer,
			}
"""
```

