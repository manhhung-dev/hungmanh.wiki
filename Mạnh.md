# Sprint Meeting 1:
* Review user stories of Sprint on 22 August 2025
* OK
# Sprint Meeting 2:
## User Story 1: PHP Syntax
As a beginner PHP learner I want to know that a PHP script always starts with So that I can write valid PHP code that runs correctly.

Acceptance Criteria:

PHP code must begin with <?php tag.

PHP code must end with ?> tag (nếu cần, với file PHP thuần có thể bỏ ?>).

Code runs without syntax error in PHP interpreter.


<pre> ```php <?php $duong = "Duong"; echo $duong . "<br>"; $age = 19; if ($age > 18) { echo "Du tuoi bau cu<br>"; } else { echo "Khong du tuoi<br>"; } $a = 5; $b = 10; $sum = $a + $b; echo "sum = $sum<br>"; ?> ``` </pre>> $duong = "Duong";
        echo $duong . "<br>";

        $age = 19;
        if ($age > 18) {    
            echo "Du tuoi bau cu<br>";
        } else {
            echo "Khong du tuoi<br>";
        }

        $a = 5;
        $b = 10;
        $sum = $a + $b;
        echo "sum = $sum<br>";