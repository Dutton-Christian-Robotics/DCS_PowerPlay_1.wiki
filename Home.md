## Notes about autonomous opmode development
- Last season's navigation subsystem code was not working properly
- Began writing backup autonomous code using setPower-based driving and timing (11/2/2022)
- Began incorporating RoadRunner into codebase. Was not able to successfully complete the tuning process with enough time to write autonomous OpMode (11/3/2022)
- Found that power/timing code from 11/2 was not working predictably—probably because of differences in battery voltage (11/3/2022)
- Took setPower/timing code and added a new method to drivetrain that allows driving based on setVelocity, which should be more resilient to voltage changes (11/3/2022)
- Wrote autonomous opmode that senses team signal sleeve and parks—reliably?—in correct signal zone. Wrote for left-hand starting position. Need to yet test how well it works on the right-hand starting position (11/3/2022)