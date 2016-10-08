**Only post contains secret CRYPT will load ;)**

`function secure_get_post($check, $id)    `    
`{    `    
    `if ($check == 1) {`    
        `$location = "./app/files/posts/post_" . $id . ".txt";`    
        `if (!file_exists($location)) {`    
            `die("<br />[#ERROR] POST DOES NOT EXISTS");`    
        `}`    
        `$x = file_get_contents($location);`    
        `if (strstr($x, CRYPT) == TRUE) {`    
        `} else {`    
            `die("<br />[#ERROR_403]");`    
        `}`    
    `}`    
`}`