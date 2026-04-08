**Create a Controller **

https://laravel.com/docs/13.x/controllers

Create Controller

```

php artisan make:controller CONTROLERNAMEContorller 

```

Base Code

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

**Create the Route**

https://laravel.com/docs/13.x/routing

