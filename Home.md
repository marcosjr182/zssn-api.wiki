ZSSN - API

### Resources

#### Flag 
```
POST /api/v1/flag/infected	Report a survivor as infected
```

#### Reports 
```
GET /api/v1/reports	List available reports
```

#### Items reports 
```
GET /api/v1/reports/items	        Items average reports
GET /api/v1/reports/items/water  	Average water quantity per survivor
GET /api/v1/reports/items/food  	Average food quantity per survivor
GET /api/v1/reports/items/medication	Average medication quantity per survivor
GET /api/v1/reports/items/ammo	        Average ammunition per survivor
GET /api/v1/reports/items/lost  	Points lost due to infection
```

#### Survivors reports 
```
GET /api/v1/reports/survivors    	Reports about survivors
GET /api/v1/reports/survivors/healthy	Percentage of healthy survivors
GET /api/v1/reports/survivors/infected	Percentage of infected survivors
```

#### Survivors 
```
GET   /api/v1/survivors	     List survivors
GET   /api/v1/survivors/:id    Get a single survivor
POST  /api/v1/survivors	     Create a new survivor
PATCH /api/v1/survivors/:id  Update survivor location
PUT   /api/v1/survivors/:id    Update survivor location
```

#### Trade 
```
POST /api/v1/trade	Trade items
```