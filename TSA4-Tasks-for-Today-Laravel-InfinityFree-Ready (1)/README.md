# Tasks for Today Management System

This Laravel TSA4 project includes:

- Public welcome, task list, task details, profile, and about pages
- Full task CRUD using a Laravel resource controller
- Soft deletion through the is_archived column
- Breeze-compatible login, registration, logout, CSRF, and auth middleware
- Authenticated task creation, editing, and archiving
- A TaskCompletedMail mailable and Blade email view
- A completion email sent only when a task changes from a non-done status to done
- The log mail driver for safe testing without a real inbox
- An InfinityFree fallback with the same task/auth behavior and completion logs

## InfinityFree

Upload and extract the ZIP contents directly into htdocs. Open /tasks to view tasks. Management actions redirect guests to /login.

Demo accounts are admin, claire, ramon, nina, and leo. The demo password is password. The fallback writes completion-email evidence to storage/logs/tasks.log.

## Laravel setup

Run composer install, copy .env.example to .env, run php artisan key:generate, run php artisan breeze:install blade, run php artisan storage:link, run php artisan migrate --seed, and run php artisan serve.

The default mail driver is log. Set TASK_NOTIFICATION_EMAIL in .env to the desired test recipient. When a pending task is changed to done, inspect the Laravel log for the generated email. Editing an already-done task does not send another email.

The protected management routes are in routes/web.php. The public routes are tasks.index and tasks.show; create, store, edit, update, and destroy are protected by auth middleware.
