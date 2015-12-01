@echo off
set /p fn=파일명 :

"C:\Program Files\7-Zip\"7z x -y %fn% classes.dex

if not errorlevel 2 (
			C:\apk_manager_6.1_fix_softdx\dex2jar-2.0\d2j-dex2jar.bat --force classes.dex
			if not errorlevel 2 (
						del classes.dex
						if not errorlevel 2 (
									"C:\Program Files\7-Zip\"7z x -y classes-dex2jar.jar -o*
									del classes-dex2jar.jar
									if not errorlevel 2 (
												C:\apk_manager_6.1_fix_softdx\dex2jar-2.0\jad.exe -o -r -sjava -d%fn%.src classes-dex2jar/**/*.class
												if not errorlevel 2 (
															del /S /Q classes-dex2jar
															if not errorlevel 2 ( rmdir /S /Q classes-dex2jar )
														)
									)
						)
			)
		 )