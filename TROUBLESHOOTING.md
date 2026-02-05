# EchoTruth Troubleshooting Guide

## Audio Upload Issues - "Analysis Failed" Error

### Root Cause Analysis

The "analysis failed" error with login redirect was caused by several issues:

1. **Missing Error Handling**: No proper error catching in controllers
2. **Authentication Issues**: JWT token validation problems
3. **AI Service Communication**: Connection failures to Python AI service
4. **Frontend Error Handling**: Generic alerts instead of specific error messages

### Fixes Implemented

#### Backend Fixes

1. **Enhanced VoiceController** (`VoiceController.java`)
   - Added comprehensive logging
   - File validation (size, type)
   - Proper error responses
   - Exception handling

2. **Improved DetectionService** (`DetectionService.java`)
   - Added detailed logging for analysis process
   - Better error propagation
   - User context tracking

3. **Enhanced AiServiceClient** (`AiServiceClient.java`)
   - Connection timeout handling
   - Retry logic preparation
   - Detailed error logging
   - Health check improvements

4. **Global Exception Handler** (`GlobalExceptionHandler.java`)
   - Consistent error responses
   - Authentication error handling
   - File upload error handling
   - Proper HTTP status codes

5. **Health Check Endpoint** (`HealthController.java`)
   - System health monitoring
   - AI service connectivity check
   - Public endpoint for monitoring

#### Frontend Fixes

1. **Enhanced Dashboard** (`Dashboard.jsx`)
   - Proper error display UI
   - File validation before upload
   - Detailed error messages
   - Better loading states

2. **Improved API Client** (`api.js`)
   - Better error logging
   - Proper FormData handling
   - Timeout configuration
   - Selective login redirects

#### Configuration Updates

1. **Application Configuration** (`application.yml`)
   - Optimized logging levels
   - Better timeout settings
   - File upload configuration
   - Error handling settings

### Testing the Fixes

#### 1. Check System Health
```bash
curl http://localhost:8080/api/v1/health
```

#### 2. Test Authentication
```bash
# Login first
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "your_username", "password": "your_password"}'

# Test auth endpoint
curl -X GET http://localhost:8080/api/v1/test/auth \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

#### 3. Test File Upload
```bash
curl -X POST http://localhost:8080/api/v1/voice/analyze \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -F "audio=@sample_audio.mp3"
```

### Common Issues and Solutions

#### Issue 1: "Authentication required" error
**Cause**: JWT token expired or invalid
**Solution**: 
- Check token in localStorage
- Re-login to get fresh token
- Check backend logs for JWT validation errors

#### Issue 2: "AI service is unavailable" error
**Cause**: Python AI service not running or unreachable
**Solution**:
- Start AI service: `cd ai-service && uvicorn app.main:app --reload --port 8000`
- Check AI service health: `curl http://localhost:8000/health`
- Verify AI service URL in application.yml

#### Issue 3: "File too large" error
**Cause**: File exceeds 50MB limit
**Solution**:
- Use smaller audio files
- Compress audio files
- Adjust limits in application.yml if needed

#### Issue 4: Network timeout errors
**Cause**: Long processing time or network issues
**Solution**:
- Check AI service performance
- Verify network connectivity
- Review timeout settings

### Monitoring and Logging

#### Backend Logs
- Location: `logs/echotruth-backend.log`
- Key patterns to watch:
  - `Authentication failed`
  - `AI service call failed`
  - `Analysis failed`
  - `File processing error`

#### Frontend Console Logs
- Open browser DevTools → Console
- Look for:
  - API request/response logs
  - Authentication errors
  - Network failures

#### Health Monitoring
- Backend health: `http://localhost:8080/api/v1/health`
- AI service health: `http://localhost:8000/health`

### Development Tips

1. **Use Debug Mode**: Run `start-debug.bat` for detailed logging
2. **Check Network Tab**: Monitor API calls in browser DevTools
3. **Test Incrementally**: Test auth → file upload → AI processing
4. **Monitor Resources**: Check CPU/memory usage during analysis

### Production Considerations

1. **Increase Timeouts**: For larger files or slower hardware
2. **Add Rate Limiting**: Prevent abuse of upload endpoints
3. **Implement Retry Logic**: For transient AI service failures
4. **Add Monitoring**: Use APM tools for production monitoring
5. **Secure File Storage**: Implement proper file cleanup and security

### Quick Fixes Checklist

- [ ] Backend service running on port 8080
- [ ] AI service running on port 8000
- [ ] Database connection working
- [ ] JWT token valid and not expired
- [ ] File size under 50MB
- [ ] Supported audio format (MP3, WAV, M4A, OGG)
- [ ] Network connectivity between services
- [ ] Proper CORS configuration
- [ ] Upload directory exists and writable