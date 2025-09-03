CREATE DATABASE SchoolDB;
CREATE TABLE Students (
        student_id INT PRIMARY KEY AUTO_INCREMENT,
            first_name VARCHAR(50),
                last_name VARCHAR(50),
                    age INT,
                        class_id INT
                        );
           ALTER TABLE Students
           ADD CONSTRAINT fk_class
           FOREIGN KEY (class_id) REFERENCES Classes(class_id);

           ALTER TABLE Classes
           ADD CONSTRAINT fk_teacher
           FOREIGN KEY (teacher_id) REFERENCES Teachers(teacher_id);

)-- Insert Teachers
INSERT INTO Teachers (first_name, last_name, subject)
VALUES ('John', 'Doe', 'Mathematics'),
       ('Mary', 'Smith', 'Science');

       -- Insert Classes
       INSERT INTO Classes (class_name, teacher_id)
       VALUES ('Grade 10', 1),
              ('Grade 11', 2);

              -- Insert Students
              INSERT INTO Students (first_name, last_name, age, class_id)
              VALUES ('Alice', 'Brown', 16, 1),
                     ('Bob', 'Johnson', 17, 2);
                     SELECT s.first_name AS student_first, s.last_name AS student_last, s.age,
                            c.class_name,
                                   t.first_name AS teacher_first, t.last_name AS teacher_last
                                   FROM Students s
                                   JOIN Classes c ON s.class_id = c.class_id
                                   JOIN Teachers t ON c.teacher_id = t.teacher_id;
                                   