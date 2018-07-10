1. #define ERESTARTSYS     512
1. #define ERESTARTNOINTR  513
1. #define ERESTARTNOHAND  514     /* restart if no handler.. */
1. #define ENOIOCTLCMD     515     /* No ioctl command */
1. #define ERESTART_RESTARTBLOCK 516 /* restart by calling sys_restart_syscall */
1. #define EPROBE_DEFER    517     /* Driver requests probe retry */
1. #define EOPENSTALE      518     /* open found a stale dentry */

1. /* Defined for the NFSv3 protocol */
1. #define EBADHANDLE      521     /* Illegal NFS file handle */
1. #define ENOTSYNC        522     /* Update synchronization mismatch */
1. #define EBADCOOKIE      523     /* Cookie is stale */
1. #define ENOTSUPP        524     /* Operation is not supported */
1. #define ETOOSMALL       525     /* Buffer or request is too small */
1. #define ESERVERFAULT    526     /* An untranslatable error occurred */
1. #define EBADTYPE        527     /* Type not supported by server */
1. #define EJUKEBOX        528     /* Request initiated, but will not complete before timeout */
1. #define EIOCBQUEUED     529     /* iocb queued, will get completion event */

