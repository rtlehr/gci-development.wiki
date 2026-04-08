## Create a Controller

https://laravel.com/docs/13.x/controllers

### Create Controller

```

php artisan make:controller CONTROLERNAMEContorller 

```

### Base Code

```

<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class CONTROLERNAMEContorller extends Controller
{
    public function index()
    {
        return inertia('PathToVuePages/Index');
    }
}

```

## Create the Route

https://laravel.com/docs/13.x/routing

I've created individual files for each sections route. Be sure to include the code below in the **routes/web.php** page

```

require __DIR__.'/NAMEOFROUTEFILE.php';

```

### Sample Route code

```

<?php
use App\Http\Controllers\PeopleController;

use Illuminate\Support\Facades\Route;

Route::get('/people', 
    [PeopleController::class, 'index'])->name('people.index');

Route::get('/people/create', 
    [PeopleController::class, 'create'])
        ->name('people.create')
        ->middleware('permission:view_admin');

```

Apply Permissions with if needed






