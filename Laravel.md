
Ларавель
    node 8.12.0 version

# Посортировать
и разбить на файлы


php artisan serve --host=192.168.1.101 --port=8113

composer.phar create-project --prefer-dist laravel/laravel . "5.5.*"

composer create-project laravel/laravel lara-vue-auth --prefer-dist

Установка
    composer create-project laravel/laravel --prefer-dist .
    composer create-project --prefer-dist laravel/laravel . "5.5.*"
    сделать конревой папку public на сервере
    дать права 777 папке storage
    дать права 777 папке bootstrap/cache

    https://laravel.com/docs/5.4/installation

    работа с фронтендом
        https://laravel.com/docs/5.4/frontend

    установка ангуляра
        https://laracasts.com/discuss/channels/laravel/laravel-53-with-angular-2-1




    добавить Sentinel

        прописать в composer.json
            require
                "cartalyst/sentinel": "2.0.*" 

        запустить 
            composer update

        config/app.php

            providers
                Cartalyst\Sentinel\Laravel\SentinelServiceProvider::class,

            aliases
                'Activation' => Cartalyst\Sentinel\Laravel\Facades\Activation::class,
                'Reminder'   => Cartalyst\Sentinel\Laravel\Facades\Reminder::class,
                'Sentinel'   => Cartalyst\Sentinel\Laravel\Facades\Sentinel::class,

            запускаем команду
                php artisan vendor:publish --provider="Cartalyst\Sentinel\Laravel\SentinelServiceProvider"


    пакет Forms & HTML
        прописать в composer.json        
            require
                "laravelcollective/html": "5.3.*"

        запускаем
            composer update

        config/app.php

            providers
                Collective\Html\HtmlServiceProvider::class

            aliases
                'Form' => Collective\Html\FormFacade::class,
                'Html' => Collective\Html\HtmlFacade::class,


    guzzle
        прописать в composer.json        
            require
                "guzzlehttp/guzzle": "^6.2"
                






чтобы создать страницу

    1
        создаем новый контроллер:

            php artisan make:controller UserData

            php artisan make:controller NoticeController

            UserData - имя нового контроллера
            создаются в папке app/Http/Controllers
            по сути это класс, который расширяет класс контроллеров
                UserData extends Controller

    2
        в классе есть метод
            public function index(){
        //        echo "Hello";
                return view('userdata.index');
            }
        этот метод выводит, все, что ему задают

    3 
        прописываем маршрут
            в папке app/Http есть файл routes.php
            в нем и задаются все маршруты
            прописывание страницы выглядит вот так:

                Route::get('/userdata', 
                    [
                        'as' => 'userdata', 
                        'uses' => 'UserData@index'
                    ]
                );
                
                UserData@index
                    указание на контроллер
            этого достаточно чтобы появилась страница с содержимим echo "Hello";, если эта строка активна

    4
        подключение шаблона
            в папке resources/views
                файл вида index.blade.php, aaa.blade.php 
                и другое
                файл подключается в контроллере функцией index()
                в которой указывается:
                    return view('userdata.index');

                userdata - папка
                index - имя файла
                разделение через точку






Создание миграции таблицы

    php artisan make:migration create_notifications --create=notifications
    php artisan make:migration create_notification_users --create=notification_users
    php artisan make:migration create_campaign_group --create=campaign_group

    php artisan make:migration create_files_table --create=files
    php artisan make:migration create_sms_prohibiting_lead_table --create=sms_prohibiting_lead

    php artisan make:migration create_user_registration_assistance_table --create=user_registration_assistance


    php artisan make:migration create_agent_purchase_state_table --create=agent_purchase_state


    form_filters_options
    addition_forms_options


Выполнить миграцию
    php artisan migrate

Откатить миграцию
    php artisan migrate:rollback



Создание модели
    php artisan make:model Models/UserRegistrationAssistance

    php artisan make:model Auth/SessionsController

    php artisan make:model Models/AgentPurchaseState

    

Контроллеры
    php artisan make:model Http/Controllers/Notice





Создание нового контроллера
    php artisan make:controller UserData




Работа с посредником (middleware)
    
    Создание посредника

        запустить
            php artisan make:middleware SentinelRedirectOperator

        прописать в App\Http\Kernel
            protected $routeMiddleware = [
              'auth' => \App\Http\Middleware\Authenticate::class,
              'auth.basic' => \Illuminate\Auth\Middleware\AuthenticateWithBasicAuth::class,
              'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,
            ];




создание сидера
    php artisan make:seeder UsersTableSeeder
    php artisan make:seeder SentinelDatabaseSeeder


Обновление базы данных

    удаление всех миграция
        php artisan migrate:reset

    добавление миграций
        php artisan migrate

        миграция с сидами (перезагрузка, если по хорошему)
            php artisan migrate:refresh --seed

    запись данных в таблицу
        php artisan db:seed --class=SentinelDatabaseSeeder
        php artisan db:seed --class=DatabaseSeeder


php artisan db:seed --class=SentinelRoleSeeder
php artisan db:seed --class=DatabaseSeeder


Переименование таблицы БД
    
    создаем миграцию для новой таблицы
        php artisan make:migration create_sphere_from_filters --create=sphere_from_filters

    копируем в нее данные полей из старой таблицы

    создаем seed c данными таблицы (если нужно)
        php artisan make:seeder SphereFiltersOptionsSeeder

    делем ресет базы данных
        php artisan migrate:reset
        проверяем чтобы все было удаленно

    удаляем ненужную миграцию
    проверяем совпадение полей миграции и сидера

    делаем миграцию

    добавляем новую модель
        php artisan make:model Models/SphereFromFilters

    копируем ее данные из старой модели

    меняем в файлах системы ссылку старой модели на новую

    удаляем старую модель




Создание сервис провайдера
    (делать через интерфейсы)
    
    1
        создаем сервис провайдер
            php artisan make:provider StatisticProvider
            php artisan make:provider AiderProvider
            
            php artisan make:provider LeadServiceProvider
    
    2
        наполняем провайдер нужными данными
            в частности, регистрируем наш класс ( в функции register() ), создаем его...
            use App\Helper\Statistics;
            $this->app->bind('statistic', function () {
                return new Statistics();
            });

    3
        в app.php в массив providers добавить App\Providers\StatisticProvider::class

    4
        создать новый класс Statistic в App\Facades
            привязать в нем вывод "statistic"

    5
        в app.php в массив aliases добавить 'Statistic' => App\Facades\Statistic::class,

    6
        в классе, в котором будет использован метод, в начале указать use Statistic
            метод Statistic->openLeads();
            можно использовать как Statistic::openLeads();



Кросс-доменные запросы
    ссылка: http://en.vedovelli.com.br/2015/web-development/Laravel-5-1-enable-CORS/
    
    1
        создание мидлвара корс
            php artisan make:middleware Cors

    2
        запихнуть данные в мидлвар /app/Http/Middleware/Cors.php

            <?php
            namespace App\Http\Middleware;

            use Closure;

            class Cors {
                public function handle($request, Closure $next)
                {
                    return $next($request)
                        ->header('Access-Control-Allow-Origin', '*')
                        ->header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
                }
            }

    3
        добавить данные в  /app/Http/Kernel.php

            protected $routeMiddleware = [
                'auth' => \App\Http\Middleware\Authenticate::class,
                'auth.basic' => \Illuminate\Auth\Middleware\AuthenticateWithBasicAuth::class,
                'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,
                'cors' => \App\Http\Middleware\Cors::class, // <<< add this line
            ];


    4
        добавить мидлвар в роут

            Route::get('breweries', ['middleware' => 'cors', function()
            {
                return \Response::json(\App\Brewery::with('beers', 'geocode')->paginate(10), 200);
            }]);




Sentinel

    установка

        - добавление в composer
            composer require cartalyst/sentinel "2.0.*"

        - добавление в config/app.php 
            
            $providers
                Cartalyst\Sentinel\Laravel\SentinelServiceProvider::class,

            $aliases
                'Activation' => Cartalyst\Sentinel\Laravel\Facades\Activation::class,
                'Reminder'   => Cartalyst\Sentinel\Laravel\Facades\Reminder::class,
                'Sentinel'   => Cartalyst\Sentinel\Laravel\Facades\Sentinel::class,

        - запустить в консоле
            php artisan vendor:publish --provider="Cartalyst\Sentinel\Laravel\SentinelServiceProvider"

        - сделать миграции
            php artisan migrate

    ссылки
        https://cartalyst.com/manual/sentinel/2.0#installation




возвращают основные пути проекта
    // Path to the project's root folder    
        echo base_path();

    // Path to the 'app' folder    
        echo app_path();        

    // Path to the 'public' folder    
        echo public_path();

    //Path to the 'app/storage' folder    
        echo storage_path();




Описание ошибкок при логировании (уровни логирования)    
    https://laravel.com/docs/5.4/errors#logging

Валидация
    https://laravel.com/docs/5.4/validation




Плагины
    
    плагин бэкапов:
        https://github.com/spatie/laravel-backup
        https://docs.spatie.be/laravel-backup/v4/installation-and-setup

    переводчик для vue:
        https://medium.com/@codebyjeff/using-laravel-translation-strings-in-vue-js-e2e35b7aafca

    vue:


    vuex:
        https://vuex.vuejs.org/ru/guide/actions.html



