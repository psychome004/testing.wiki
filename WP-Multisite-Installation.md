

1. Download wordpress
2. Create database for the same
3. Open localhost/didrectory-name
4. After the installation process
5. Open wp-config.php and add 

`/** Multisite */`

`define('WP_ALLOW_MULTISITE', true);`

above the line reading **That’s all, stop editing! Happy publishing.**

6. Save and open backend -> Tools section
7. Follow the instructions on that page
8. When modifying .htaccess put everything inside `<IfModule mod_rewrite.c></IfModule>`
9. Refresh the backend
10. Done