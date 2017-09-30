# Laravel Task Scheduling with Cron Job
> app/Console/Commands/Data.php

    protected $signature = 'data:insert'; // Membuat command baru, php artisan data:insert
    protected $description = 'Creating new random data'; // Deskripsi command
    public function handle(\Faker\Generator $faker) // Fungsi yang dieksekusi ketika command dijalankan