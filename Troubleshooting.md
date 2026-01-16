# Troubleshooting
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Troubleshooting](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Troubleshooting)

Common issues and solutions for CraftKontrol SocialWorker.

## Device Connection Issues

### Device Not Detected

**Symptoms:** Status bar shows "Device: Not Connected" (red indicator)

**Solutions:**
1. **Check USB cable** - Try a different cable (data cable, not charge-only)
2. **Enable USB Debugging**:
   - Settings → Developer Options → USB Debugging
   - If Developer Options missing: Settings → About Phone → Tap Build Number 7 times
3. **Allow USB Debugging**: Tap "Allow" on device popup
4. **Check USB mode**: Change from "Charging" to "File Transfer (MTP)" or "PTP"
5. **Restart ADB server**:
   ```bash
   adb kill-server
   adb start-server
   adb devices
   ```
6. **Try different USB port**: Front panel ports sometimes have power issues
7. **Update USB drivers** (Windows): Install device manufacturer's USB drivers
8. **Check ADB path**: Settings → ADB → Verify adb.exe path is correct

### Device Shows as "Unauthorized"

**Symptoms:** `adb devices` shows device as "unauthorized"

**Solutions:**
1. **Revoke USB debugging authorizations**:
   - Settings → Developer Options → Revoke USB debugging authorizations
2. **Reconnect device** - Should prompt for authorization again
3. **Check "Always allow from this computer"**
4. **Clear ADB keys** on device
5. **Regenerate ADB keys** on computer:
   ```bash
   rm ~/.android/adbkey*  # Linux/Mac
   del %USERPROFILE%\.android\adbkey*  # Windows
   adb kill-server
   adb start-server
   ```

### Device Shows as "Offline"

**Symptoms:** Device detected but marked as "offline"

**Solutions:**
1. **Reboot device**
2. **Reconnect USB cable**
3. **Kill and restart ADB**:
   ```bash
   adb kill-server
   adb start-server
   ```
4. **Check device storage** - Full storage can cause offline status
5. **Disable and re-enable USB debugging**

## scrcpy Issues

### scrcpy Won't Start

**Symptoms:** No preview window appears, error in logs

**Solutions:**
1. **Verify scrcpy path**: Settings → scrcpy → Browse to scrcpy.exe
2. **Test scrcpy manually**:
   ```bash
   scrcpy --version
   scrcpy  # Should open phone preview
   ```
3. **Check device connection**: Must be connected via ADB first
4. **Close existing scrcpy** instances
5. **Update scrcpy**: Download latest from [GitHub releases](https://github.com/Genymobile/scrcpy/releases)
6. **Check display server** (Linux): Ensure X11 or Wayland is running
7. **Firewall/Antivirus**: Allow scrcpy.exe through firewall

### scrcpy Window Appears Then Closes

**Symptoms:** Preview window flashes briefly then disappears

**Solutions:**
1. **Check device screen is on**
2. **Unlock device**
3. **Disable screen timeout**: Settings → Display → Screen timeout → Never
4. **Check logs** in Logs tab for specific error
5. **Try lower resolution**: Settings → scrcpy → Reduce window size
6. **Disable GPU acceleration**: Add --no-display to scrcpy args

### scrcpy Lag or Stuttering

**Symptoms:** Preview is slow or choppy

**Solutions:**
1. **Reduce bit rate**: Settings → scrcpy → Add `--bit-rate=2M`
2. **Lower max FPS**: Add `--max-fps=30`
3. **Use H.265 codec**: Add `--video-codec=h265` (if device supports)
4. **Close other applications**
5. **Use better USB cable** (USB 3.0+)
6. **Check CPU usage** - high CPU can cause lag

## Workflow Execution Issues

### Actions Don't Execute

**Symptoms:** Workflow runs but nothing happens on device

**Solutions:**
1. **Run Learn Mode**: Re-learn elements for current app version
2. **Check app is open**: Open target app on device first
3. **Navigate to correct screen**: Be on the page where action should occur
4. **Check rate limits**: View Settings → Rate Limiting → Adjust limits
5. **Test elements**: Use Learn Mode → Test buttons to verify mapping
6. **Review execution dialog**: Check for specific error messages
7. **Check device permissions**: Grant all requested app permissions

### Workflow Stops Unexpectedly

**Symptoms:** Execution halts before completing

**Solutions:**
1. **Check execution dialog logs** for error messages
2. **Verify loop limits**: Ensure loops don't exceed max iterations
3. **Check condition logic**: Review Condition node expressions
4. **Rate limit reached**: Check Settings → Rate Limiting status
5. **Device went to sleep**: Disable sleep in Developer Options
6. **Emergency stop triggered**: Check if Ctrl+Shift+Esc was pressed
7. **Out of memory**: Close other apps, restart CKSW

### Wrong Elements Tapped

**Symptoms:** System taps incorrect buttons or locations

**Solutions:**
1. **Update Learn Mode**: UI may have changed, re-learn elements
2. **Check screen resolution**: Ensure device resolution matches learned elements
3. **Verify app version**: Major updates change UI layouts
4. **Clear fallback strategies**: Remove overly broad fallback IDs
5. **Test in isolation**: Use Test button in Learn Mode
6. **Check for popups/overlays**: Dismiss any blocking elements first
7. **Review anchor tap parameters**: Ensure resource-id is specific

## AI Integration Issues

### Mistral API Errors

**Symptoms:** AI nodes fail with API error messages

**Solutions:**
1. **Verify API key**: Settings → Mistral AI → Check key is correct (starts with `sk-`)
2. **Check internet connection**
3. **Verify account credits**: Login to [Mistral Console](https://console.mistral.ai/)
4. **Check API endpoint**: Should be `https://api.mistral.ai/v1`
5. **Increase timeout**: Settings → Mistral AI → Timeout (default 30s)
6. **Try different model**: Switch to `mistral-small-latest`
7. **Check rate limits**: Mistral has API rate limits
8. **Review API status**: Check [Mistral status page](https://status.mistral.ai/)

### AI Responses Are Poor Quality

**Symptoms:** AI generates irrelevant or nonsensical content

**Solutions:**
1. **Improve prompts**: Edit prompt templates in AI nodes
2. **Provide more context**: Use Anchor Extract or AI Analyze first
3. **Try different model**: mistral-medium or mistral-large for better quality
4. **Check input data**: Ensure AI Analyze receives valid UI data
5. **Review AI personality settings**: Adjust tone/language/engagement
6. **Increase temperature** (creativity): Settings → Mistral AI → Temperature
7. **Add more examples**: Include few-shot examples in prompts

### AI Decision Always Same

**Symptoms:** AI Decision node picks same option repeatedly

**Solutions:**
1. **Enable history**: Connect History Load to AI Decision input
2. **Increase balancing weight**: AI Decision uses last 50 decisions for balance
3. **Review decision criteria**: Check prompt configuration
4. **Add more options**: Give AI more choices beyond like/skip
5. **Check randomness**: Some determinism is intentional for consistency
6. **Clear decision history**: Database → Delete AI decision history

## OCR Issues

### OCR Returns Empty Text

**Symptoms:** OCR node outputs blank/empty string

**Solutions:**
1. **Check image quality**: Screenshot must be clear and legible
2. **Verify OCR provider**: Settings → OCR → Choose Tesseract/OCR.Space/Google Vision
3. **Install Tesseract**: Required for local OCR
   ```bash
   # Windows: Download from GitHub
   # Linux: sudo apt install tesseract-ocr
   # Mac: brew install tesseract
   ```
4. **Configure Tesseract path**: Settings → OCR → Tesseract path
5. **Check language**: OCR node → Language parameter (eng, fra, spa, etc.)
6. **Improve crop region**: OCR node → Adjust x/y/width/height percentages
7. **Use Google Vision**: Most reliable but requires API key

### OCR Returns Wrong Text

**Symptoms:** Text extracted but incorrect

**Solutions:**
1. **Improve image crop**: Make crop tighter around target text
2. **Increase image resolution**: Take higher quality screenshots
3. **Try different OCR provider**: Google Vision > OCR.Space > Tesseract (reliability)
4. **Adjust OCR parameters**: Try different PSM modes in Tesseract
5. **Pre-process image**: Increase contrast, convert to grayscale
6. **Check language setting**: Ensure correct language code
7. **Use OCR.Space or Google Vision**: Better than Tesseract for complex text

## Performance Issues

### Application Slow or Freezing

**Symptoms:** UI is unresponsive or laggy

**Solutions:**
1. **Close other applications**: Free up RAM
2. **Reduce log level**: Settings → Logging → Set to INFO or WARNING
3. **Disable debug logging**: Settings → Advanced → Debug mode OFF
4. **Clear old logs**: Delete files in logs/ folder
5. **Compact database**: Settings → Database → Compact
6. **Reduce screenshot frequency**: Avoid screenshots in tight loops
7. **Restart application** periodically
8. **Check system resources**: Task Manager/Activity Monitor

### High CPU Usage

**Symptoms:** CPU at 100%, computer fan loud

**Solutions:**
1. **Close scrcpy** when not needed
2. **Reduce workflow execution speed**: Add Wait nodes
3. **Disable animations**: Settings → UI → Disable animations
4. **Limit concurrent operations**: Avoid too many Fork branches
5. **Check for infinite loops**: Verify loop exit conditions
6. **Update Python**: Ensure latest Python 3.10+
7. **Profile workflow**: Identify slow nodes using execution times

### High Memory Usage

**Symptoms:** Application uses excessive RAM

**Solutions:**
1. **Clear screenshot cache** periodically
2. **Limit history depth**: Settings → History → Max entries
3. **Avoid storing large data** in context variables
4. **Restart application** every few hours
5. **Check for memory leaks**: Report if memory grows continuously
6. **Reduce loop iterations**: Don't loop thousands of times
7. **Close unused tabs** in Node Editor

## Database Issues

### Database Locked

**Symptoms:** "Database is locked" error in logs

**Solutions:**
1. **Close other CKSW instances**: Only run one at a time
2. **Check file permissions**: Ensure database/ folder is writable
3. **Wait and retry**: Temporary locks usually clear quickly
4. **Restart application**
5. **Backup and recreate**: Copy database, delete original, let CKSW recreate

### History Not Saving

**Symptoms:** Action history not appearing in Statistics/History

**Solutions:**
1. **Check History Save node**: Must be present in workflow
2. **Verify auto-capture**: Some nodes auto-save, others require History Save
3. **Check database path**: Settings → Database → Verify path
4. **Test database write**: Settings → Database → Test connection
5. **Check disk space**: Ensure drive has free space
6. **Review database permissions**: File must be writable

### Statistics Show No Data

**Symptoms:** Statistics tab shows empty charts

**Solutions:**
1. **Execute workflows**: No data until actions are performed
2. **Check date range**: Statistics tab → Adjust time range
3. **Verify History Save nodes**: Workflows must save to database
4. **Enable synthetic data** (testing): Settings → Statistics → Use fake data
5. **Check database query**: Logs may show SQL errors
6. **Reload statistics**: Close and reopen Statistics tab

## Platform-Specific Issues

### TikTok UI Dump Fails

**Symptoms:** "Could not get idle state" error

**Solutions:**
1. **Pause video first**: Tap screen to pause playback
2. **Use auto-retry**: CKSW automatically pauses and retries
3. **Wait longer**: Add Wait node before UI Dump
4. **Close overlays**: Dismiss any popups/dialogs
5. **Navigate away**: Go to a static page (Profile, Settings)

### TikTok Elements Keep Moving

**Symptoms:** Like/Follow buttons change position frequently

**Solutions:**
1. **Use fallback strategies**: Configure multiple fallback IDs
2. **Update Learn Mode** regularly
3. **Use Anchor Tap** instead of coordinate tap
4. **Check app version**: Update to latest stable version
5. **Test on consistent content**: Some video formats have different layouts

## Import/Export Issues

### Cannot Load Template

**Symptoms:** "Invalid JSON" or workflow won't load

**Solutions:**
1. **Check file format**: Must be .json file
2. **Validate JSON syntax**: Use online JSON validator
3. **Check file path**: No special characters in path
4. **Verify permissions**: File must be readable
5. **Try different template**: Test with known-good template
6. **Check file encoding**: Save as UTF-8
7. **Review error message**: Logs show specific JSON error

### Cannot Save Workflow

**Symptoms:** Save dialog fails or file not created

**Solutions:**
1. **Check write permissions**: Destination folder must be writable
2. **Check disk space**: Ensure free space available
3. **Avoid special characters**: Use alphanumeric filenames
4. **Close file if open**: Don't save over open file
5. **Try different location**: Save to desktop first
6. **Check filename length**: Keep under 255 characters

## Logs and Debugging

### Where to Find Logs

**Application Logs:**
- `logs/app.log` - Main application log
- `logs/automation.log` - Workflow execution log
- UI Logs tab - Real-time log viewer

**System Logs:**
- ADB logs: `adb logcat`
- System event viewer (Windows)
- Console output when running from terminal

### Enabling Debug Mode

1. Settings → Advanced → Enable Debug Logging
2. Restart application
3. Reproduce issue
4. Check logs/app.log for detailed trace
5. Disable when done (creates large log files)

### Reporting Issues

When seeking help, include:
1. **CKSW version**: Help → About
2. **OS and version**: Windows 10/11, Ubuntu 22.04, etc.
3. **Python version**: `python --version`
4. **Device model**: Phone manufacturer and model
5. **Android version**: Settings → About Phone
6. **App being automated**: TikTok version, etc.
7. **Error messages**: Copy from logs
8. **Steps to reproduce**: Detailed workflow
9. **Screenshots**: Of error dialogs
10. **Log files**: Attach relevant logs

## Emergency Procedures

### Immediate Stop

**Global hotkey:** `Ctrl+Shift+Esc`

Stops workflow execution immediately from anywhere.

### Force Stop Application

If application hangs:
```bash
# Windows
taskkill /F /IM python.exe

# Linux/Mac
killall python3
```

### Reset Configuration

If settings corrupted:
1. Close CKSW
2. Backup `config.json`
3. Delete `config.json`
4. Restart CKSW (creates default config)
5. Reconfigure manually

### Reset Database

If database corrupted:
1. Close CKSW
2. Backup `database/socialworker.db`
3. Delete database file
4. Restart CKSW (creates fresh database)
5. Note: Loses all history

### Nuclear Reset

Complete fresh start:
1. Close CKSW
2. Backup important files (workflows, elements.json)
3. Delete entire CKSW folder
4. Reinstall from scratch
5. Restore backed up workflows

## Getting Help

### Self-Help Resources

1. **Wiki documentation**: Browse all wiki pages
2. **Template workflows**: Study pre-built examples
3. **Logs**: Check logs/app.log for clues
4. **GitHub Issues**: Search existing issues
5. **YouTube tutorials**: Video guides (if available)

### Community Support

1. **GitHub Discussions**: Ask questions
2. **GitHub Issues**: Report bugs
3. **Discord**: Real-time community chat (if available)

### Professional Support

Contact: arnaud@artcraft-visuals.com

Include detailed issue description and logs.

## Prevention Tips

### Best Practices

1. **Keep backups**: Regularly backup workflows and config
2. **Test incrementally**: Don't build huge workflows without testing
3. **Use version control**: Git for workflow templates
4. **Document changes**: Note when you update elements
5. **Stay updated**: Keep CKSW, Python, dependencies current
6. **Monitor logs**: Check for warnings regularly
7. **Review rate limits**: Don't push platform limits
8. **Graceful degradation**: Handle errors in workflows

### Maintenance Schedule

**Daily:**
- Check device connection
- Review execution logs
- Test critical workflows

**Weekly:**
- Backup database and workflows
- Clear old logs
- Update Learn Mode if app updated
- Review statistics for anomalies

**Monthly:**
- Update dependencies
- Clean up unused workflows
- Optimize database
- Review and update rate limits
- Update documentation

## Known Issues

### Current Limitations

1. **Single device support**: Cannot control multiple devices simultaneously
2. **No iOS support**: Android only (ADB limitation)
3. **No wireless ADB**: USB connection required (security)
4. **Platform updates break Learn Mode**: Must re-learn after major app updates
5. **OCR accuracy varies**: Depends on text quality and provider

### Planned Features

Check GitHub Roadmap for:
- Multi-device support
- Wireless debugging
- iOS support (via alternative method)
- Visual workflow debugger
- Cloud sync for templates

## Additional Resources

- [Installation & Setup](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Installation-Setup)
- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode)
- [Core Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Core-Systems)
- [User Interface](https://github.com/CraftKontrol/CKSW-Wiki/wiki/User-Interface)
