# Logger Module specified for Bot

This Module Logs data with Loglevel based on call

`import logger
logger = logger.logging(module='Your Module Name')`

and the functions called:  
* logger.debug(message='', extra='')   # creates an debug line in log
* logger.info(message='', extra='')    # creates an info line in log
* logger.warning(message='', extra='') # creates an warn line in log
* logger.error(message='', extra='')   # creates an error line in log

if you call an error please use an errorcode codes from framework and build-in fuctions can be found in wiki (wip)