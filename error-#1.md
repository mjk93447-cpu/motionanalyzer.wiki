아래 에러를 수정해라.

Traceback (most recent call last):
  File "gui_entry.py", line 77, in <module>
  File "gui_entry.py", line 73, in main
  File "click\core.py", line 1485, in __call__
  File "click\core.py", line 1406, in main
  File "click\core.py", line 1873, in invoke
  File "click\core.py", line 1269, in invoke
  File "click\core.py", line 824, in invoke
  File "streamlit\web\cli.py", line 251, in main_run
    _main_run(path_str, args, flag_options=kwargs)
  File "streamlit\web\cli.py", line 298, in _main_run
    bootstrap.load_config_options(flag_options=flag_options or {})
  File "streamlit\web\bootstrap.py", line 323, in load_config_options
    config.get_config_options(force_reparse=True, options_from_flags=options_from_flags)
  File "streamlit\config.py", line 2743, in get_config_options
    _on_config_parsed.send()
  File "blinker\base.py", line 249, in send
  File "streamlit\config.py", line 2877, in receiver
    func_with_lock()
  File "streamlit\config.py", line 2885, in func_with_lock
    func()
  File "streamlit\config.py", line 2762, in _check_conflicts
    raise RuntimeError(
RuntimeError: server.port does not work when global.developmentMode is true.

에러 수정이 끝나면 에러 테스트하고 깃허브 커밋 푸시 후 윈도우 exe 프로그램만 액션에 생성해라
