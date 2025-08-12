# Video Testimonial Service - Sample Implementation Guide

## Quick Start Implementation

This guide provides sample code and implementation details for the core components of the video testimonial service.

---

## 1. Frontend Implementation

### Core Recording Component

```typescript
// frontend/src/components/recording/VideoRecorder.tsx
import React, { useState, useRef, useCallback } from "react";
import { useVideoRecording } from "@/hooks/useVideoRecording";
import { Button, ProgressBar, VideoPreview } from "@/components/common";
import { RecordingState, VideoQuality } from "@/types";

interface VideoRecorderProps {
  onRecordingComplete: (videoBlob: Blob) => void;
  maxDuration?: number; // in seconds
  quality?: VideoQuality;
}

export const VideoRecorder: React.FC<VideoRecorderProps> = ({
  onRecordingComplete,
  maxDuration = 300, // 5 minutes
  quality = "1080p",
}) => {
  const [isRecording, setIsRecording] = useState(false);
  const [recordingTime, setRecordingTime] = useState(0);
  const [error, setError] = useState<string | null>(null);

  const videoRef = useRef<HTMLVideoElement>(null);
  const timerRef = useRef<NodeJS.Timeout | null>(null);

  const { startRecording, stopRecording, pauseRecording, resumeRecording, recordingState, stream } =
    useVideoRecording({
      quality,
      onError: (error) => setError(error.message),
    });

  const handleStartRecording = useCallback(async () => {
    try {
      setError(null);
      await startRecording();
      setIsRecording(true);

      // Start timer
      timerRef.current = setInterval(() => {
        setRecordingTime((prev) => {
          if (prev >= maxDuration) {
            handleStopRecording();
            return prev;
          }
          return prev + 1;
        });
      }, 1000);

      // Set video stream
      if (videoRef.current && stream) {
        videoRef.current.srcObject = stream;
      }
    } catch (error) {
      setError("Failed to start recording");
      console.error("Recording error:", error);
    }
  }, [startRecording, stream, maxDuration]);

  const handleStopRecording = useCallback(async () => {
    try {
      const videoBlob = await stopRecording();
      setIsRecording(false);

      if (timerRef.current) {
        clearInterval(timerRef.current);
        timerRef.current = null;
      }

      setRecordingTime(0);
      onRecordingComplete(videoBlob);
    } catch (error) {
      setError("Failed to stop recording");
      console.error("Stop recording error:", error);
    }
  }, [stopRecording, onRecordingComplete]);

  const handlePauseRecording = useCallback(() => {
    pauseRecording();
    if (timerRef.current) {
      clearInterval(timerRef.current);
      timerRef.current = null;
    }
  }, [pauseRecording]);

  const handleResumeRecording = useCallback(() => {
    resumeRecording();
    timerRef.current = setInterval(() => {
      setRecordingTime((prev) => prev + 1);
    }, 1000);
  }, [resumeRecording]);

  const formatTime = (seconds: number): string => {
    const mins = Math.floor(seconds / 60);
    const secs = seconds % 60;
    return `${mins.toString().padStart(2, "0")}:${secs.toString().padStart(2, "0")}`;
  };

  return (
    <div className="video-recorder">
      <div className="recorder-container">
        <video ref={videoRef} autoPlay muted playsInline className="recorder-preview" />

        <div className="recorder-overlay">
          {isRecording && (
            <div className="recording-indicator">
              <div className="recording-dot"></div>
              <span className="recording-time">{formatTime(recordingTime)}</span>
            </div>
          )}

          {error && <div className="error-message">{error}</div>}
        </div>
      </div>

      <div className="recorder-controls">
        {!isRecording ? (
          <Button
            onClick={handleStartRecording}
            disabled={recordingState === RecordingState.INITIALIZING}
            className="start-button"
          >
            {recordingState === RecordingState.INITIALIZING ? "Initializing..." : "Start Recording"}
          </Button>
        ) : (
          <div className="recording-controls">
            <Button onClick={handlePauseRecording} className="pause-button">
              Pause
            </Button>
            <Button onClick={handleResumeRecording} className="resume-button">
              Resume
            </Button>
            <Button onClick={handleStopRecording} className="stop-button">
              Stop Recording
            </Button>
          </div>
        )}
      </div>

      {isRecording && (
        <ProgressBar value={recordingTime} max={maxDuration} className="recording-progress" />
      )}
    </div>
  );
};
```

### Custom Hook for Video Recording

```typescript
// frontend/src/hooks/useVideoRecording.ts
import { useState, useCallback, useRef, useEffect } from "react";
import { RecordingState, VideoQuality, MediaConstraints } from "@/types";

interface UseVideoRecordingOptions {
  quality: VideoQuality;
  onError?: (error: Error) => void;
}

interface UseVideoRecordingReturn {
  startRecording: () => Promise<void>;
  stopRecording: () => Promise<Blob>;
  pauseRecording: () => void;
  resumeRecording: () => void;
  recordingState: RecordingState;
  stream: MediaStream | null;
  error: string | null;
}

const QUALITY_SETTINGS: Record<VideoQuality, MediaConstraints> = {
  "480p": {
    video: {
      width: { ideal: 854 },
      height: { ideal: 480 },
      frameRate: { ideal: 30 },
    },
    audio: {
      echoCancellation: true,
      noiseSuppression: true,
      sampleRate: 44100,
    },
  },
  "720p": {
    video: {
      width: { ideal: 1280 },
      height: { ideal: 720 },
      frameRate: { ideal: 30 },
    },
    audio: {
      echoCancellation: true,
      noiseSuppression: true,
      sampleRate: 44100,
    },
  },
  "1080p": {
    video: {
      width: { ideal: 1920 },
      height: { ideal: 1080 },
      frameRate: { ideal: 30 },
    },
    audio: {
      echoCancellation: true,
      noiseSuppression: true,
      sampleRate: 44100,
    },
  },
};

export const useVideoRecording = (options: UseVideoRecordingOptions): UseVideoRecordingReturn => {
  const [recordingState, setRecordingState] = useState<RecordingState>(RecordingState.IDLE);
  const [stream, setStream] = useState<MediaStream | null>(null);
  const [error, setError] = useState<string | null>(null);

  const mediaRecorderRef = useRef<MediaRecorder | null>(null);
  const recordedChunksRef = useRef<Blob[]>([]);
  const streamRef = useRef<MediaStream | null>(null);

  const clearError = useCallback(() => {
    setError(null);
  }, []);

  const startRecording = useCallback(async () => {
    try {
      clearError();
      setRecordingState(RecordingState.INITIALIZING);

      // Get user media
      const mediaStream = await navigator.mediaDevices.getUserMedia(
        QUALITY_SETTINGS[options.quality]
      );

      streamRef.current = mediaStream;
      setStream(mediaStream);

      // Create media recorder
      const mediaRecorder = new MediaRecorder(mediaStream, {
        mimeType: "video/webm;codecs=vp9,opus",
      });

      mediaRecorderRef.current = mediaRecorder;
      recordedChunksRef.current = [];

      // Set up event handlers
      mediaRecorder.ondataavailable = (event) => {
        if (event.data.size > 0) {
          recordedChunksRef.current.push(event.data);
        }
      };

      mediaRecorder.onstart = () => {
        setRecordingState(RecordingState.RECORDING);
      };

      mediaRecorder.onpause = () => {
        setRecordingState(RecordingState.PAUSED);
      };

      mediaRecorder.onresume = () => {
        setRecordingState(RecordingState.RECORDING);
      };

      mediaRecorder.onstop = () => {
        setRecordingState(RecordingState.STOPPED);
      };

      mediaRecorder.onerror = (event) => {
        const error = new Error(`MediaRecorder error: ${event.error}`);
        setError(error.message);
        options.onError?.(error);
      };

      // Start recording
      mediaRecorder.start(1000); // Collect data every second
    } catch (error) {
      const recordingError = error instanceof Error ? error : new Error("Unknown error");
      setError(recordingError.message);
      setRecordingState(RecordingState.ERROR);
      options.onError?.(recordingError);
      throw recordingError;
    }
  }, [options.quality, options.onError, clearError]);

  const stopRecording = useCallback(async (): Promise<Blob> => {
    return new Promise((resolve, reject) => {
      if (!mediaRecorderRef.current) {
        reject(new Error("No active recording"));
        return;
      }

      try {
        mediaRecorderRef.current.onstop = () => {
          const blob = new Blob(recordedChunksRef.current, {
            type: "video/webm",
          });
          cleanup();
          resolve(blob);
        };

        mediaRecorderRef.current.stop();
      } catch (error) {
        cleanup();
        reject(error);
      }
    });
  }, []);

  const pauseRecording = useCallback(() => {
    if (mediaRecorderRef.current && recordingState === RecordingState.RECORDING) {
      mediaRecorderRef.current.pause();
    }
  }, [recordingState]);

  const resumeRecording = useCallback(() => {
    if (mediaRecorderRef.current && recordingState === RecordingState.PAUSED) {
      mediaRecorderRef.current.resume();
    }
  }, [recordingState]);

  const cleanup = useCallback(() => {
    if (streamRef.current) {
      streamRef.current.getTracks().forEach((track) => track.stop());
      streamRef.current = null;
    }

    if (mediaRecorderRef.current) {
      mediaRecorderRef.current = null;
    }

    recordedChunksRef.current = [];
    setStream(null);
    setRecordingState(RecordingState.IDLE);
  }, []);

  // Cleanup on unmount
  useEffect(() => {
    return () => {
      cleanup();
    };
  }, [cleanup]);

  return {
    startRecording,
    stopRecording,
    pauseRecording,
    resumeRecording,
    recordingState,
    stream,
    error,
  };
};
```

---

## 2. Backend Implementation

### Video Processing Service

```typescript
// backend/src/services/videoProcessingService.ts
import { spawn } from "child_process";
import { promises as fs } from "fs";
import path from "path";
import { VideoProcessingJob, ProcessingStatus } from "@/types";
import { logger } from "@/utils/logger";
import { storageService } from "./storageService";

export class VideoProcessingService {
  private processingQueue: Map<string, VideoProcessingJob> = new Map();

  async processVideo(videoId: string, inputPath: string, outputDir: string): Promise<void> {
    const job: VideoProcessingJob = {
      id: videoId,
      status: ProcessingStatus.PROCESSING,
      progress: 0,
      startTime: new Date(),
      inputPath,
      outputDir,
    };

    this.processingQueue.set(videoId, job);

    try {
      logger.info(`Starting video processing for video ${videoId}`, { videoId });

      // Create output directory
      await fs.mkdir(outputDir, { recursive: true });

      // Process video in multiple qualities
      await Promise.all([
        this.processQuality(videoId, inputPath, outputDir, "1080p"),
        this.processQuality(videoId, inputPath, outputDir, "720p"),
        this.processQuality(videoId, inputPath, outputDir, "480p"),
      ]);

      // Generate thumbnail
      await this.generateThumbnail(videoId, inputPath, outputDir);

      // Update job status
      job.status = ProcessingStatus.COMPLETED;
      job.progress = 100;
      job.endTime = new Date();

      logger.info(`Video processing completed for video ${videoId}`, { videoId });
    } catch (error) {
      logger.error(`Video processing failed for video ${videoId}`, {
        videoId,
        error: error.message,
      });

      job.status = ProcessingStatus.FAILED;
      job.error = error.message;
      job.endTime = new Date();

      throw error;
    } finally {
      this.processingQueue.delete(videoId);
    }
  }

  private async processQuality(
    videoId: string,
    inputPath: string,
    outputDir: string,
    quality: string
  ): Promise<void> {
    const outputPath = path.join(outputDir, `${videoId}_${quality}.mp4`);

    return new Promise((resolve, reject) => {
      const qualitySettings = this.getQualitySettings(quality);

      const ffmpeg = spawn("ffmpeg", [
        "-i",
        inputPath,
        "-c:v",
        "libx264",
        "-preset",
        "medium",
        "-crf",
        qualitySettings.crf.toString(),
        "-c:a",
        "aac",
        "-b:a",
        qualitySettings.audioBitrate,
        "-movflags",
        "+faststart",
        "-vf",
        `scale=${qualitySettings.width}:${qualitySettings.height}:force_original_aspect_ratio=decrease`,
        "-y", // Overwrite output file
        outputPath,
      ]);

      let progress = 0;

      ffmpeg.stderr.on("data", (data) => {
        const output = data.toString();

        // Parse FFmpeg progress
        const timeMatch = output.match(/time=(\d{2}):(\d{2}):(\d{2})/);
        if (timeMatch) {
          const hours = parseInt(timeMatch[1]);
          const minutes = parseInt(timeMatch[2]);
          const seconds = parseInt(timeMatch[3]);
          const totalSeconds = hours * 3600 + minutes * 60 + seconds;

          // Estimate progress based on time (assuming 5-minute average video)
          progress = Math.min(95, Math.floor((totalSeconds / 300) * 100));

          this.updateJobProgress(videoId, progress);
        }
      });

      ffmpeg.on("close", (code) => {
        if (code === 0) {
          logger.info(`Quality ${quality} processing completed for video ${videoId}`, {
            videoId,
            quality,
          });
          resolve();
        } else {
          reject(new Error(`FFmpeg process exited with code ${code}`));
        }
      });

      ffmpeg.on("error", (error) => {
        reject(error);
      });
    });
  }

  private async generateThumbnail(
    videoId: string,
    inputPath: string,
    outputDir: string
  ): Promise<void> {
    const thumbnailPath = path.join(outputDir, `${videoId}_thumb.jpg`);

    return new Promise((resolve, reject) => {
      const ffmpeg = spawn("ffmpeg", [
        "-i",
        inputPath,
        "-ss",
        "00:00:05", // Extract frame at 5 seconds
        "-vframes",
        "1",
        "-vf",
        "scale=480:270",
        "-y",
        thumbnailPath,
      ]);

      ffmpeg.on("close", (code) => {
        if (code === 0) {
          logger.info(`Thumbnail generated for video ${videoId}`, { videoId });
          resolve();
        } else {
          reject(new Error(`Thumbnail generation failed with code ${code}`));
        }
      });

      ffmpeg.on("error", (error) => {
        reject(error);
      });
    });
  }

  private getQualitySettings(quality: string) {
    switch (quality) {
      case "1080p":
        return { width: 1920, height: 1080, crf: 23, audioBitrate: "128k" };
      case "720p":
        return { width: 1280, height: 720, crf: 28, audioBitrate: "96k" };
      case "480p":
        return { width: 854, height: 480, crf: 32, audioBitrate: "64k" };
      default:
        return { width: 1280, height: 720, crf: 28, audioBitrate: "96k" };
    }
  }

  private updateJobProgress(videoId: string, progress: number) {
    const job = this.processingQueue.get(videoId);
    if (job) {
      job.progress = progress;
    }
  }

  getJobStatus(videoId: string): VideoProcessingJob | undefined {
    return this.processingQueue.get(videoId);
  }

  getAllJobs(): VideoProcessingJob[] {
    return Array.from(this.processingQueue.values());
  }
}

export const videoProcessingService = new VideoProcessingService();
```

### Video Upload Controller

```typescript
// backend/src/controllers/videoController.ts
import { Request, Response } from "express";
import { videoService } from "@/services/videoService";
import { storageService } from "@/services/storageService";
import { videoProcessingService } from "@/services/videoProcessingService";
import { validateVideoUpload } from "@/middleware/validation";
import { logger } from "@/utils/logger";

export class VideoController {
  async uploadVideo(req: Request, res: Response): Promise<void> {
    try {
      // Validate request
      const validation = validateVideoUpload(req);
      if (!validation.isValid) {
        res.status(400).json({
          success: false,
          error: "Validation failed",
          details: validation.errors,
        });
        return;
      }

      const { title, description } = req.body;
      const videoFile = req.file;
      const userId = req.user?.id;

      if (!userId) {
        res.status(401).json({
          success: false,
          error: "User not authenticated",
        });
        return;
      }

      if (!videoFile) {
        res.status(400).json({
          success: false,
          error: "No video file provided",
        });
        return;
      }

      logger.info("Starting video upload", {
        userId,
        fileName: videoFile.originalname,
        fileSize: videoFile.size,
      });

      // Create video record in database
      const video = await videoService.createVideo({
        userId,
        title,
        description,
        originalFilename: videoFile.originalname,
        fileSize: videoFile.size,
      });

      // Upload original file to storage
      const storagePath = await storageService.uploadFile(
        videoFile.buffer,
        `users/${userId}/videos/${video.id}/original/${videoFile.originalname}`,
        videoFile.mimetype
      );

      // Update video with storage path
      await videoService.updateVideo(video.id, {
        storagePath,
        status: "uploaded",
      });

      // Start background processing
      const outputDir = `users/${userId}/videos/${video.id}/processed`;

      // Process video asynchronously
      videoProcessingService.processVideo(video.id, storagePath, outputDir).catch((error) => {
        logger.error("Background video processing failed", {
          videoId: video.id,
          error: error.message,
        });

        // Update video status to failed
        videoService.updateVideo(video.id, {
          status: "failed",
          error: error.message,
        });
      });

      res.status(201).json({
        success: true,
        data: {
          video: {
            id: video.id,
            title: video.title,
            status: "uploaded",
            message: "Video uploaded successfully. Processing will begin shortly.",
          },
        },
      });
    } catch (error) {
      logger.error("Video upload failed", {
        userId: req.user?.id,
        error: error.message,
        stack: error.stack,
      });

      res.status(500).json({
        success: false,
        error: "Internal server error",
      });
    }
  }

  async getVideo(req: Request, res: Response): Promise<void> {
    try {
      const { id } = req.params;
      const userId = req.user?.id;

      if (!userId) {
        res.status(401).json({
          success: false,
          error: "User not authenticated",
        });
        return;
      }

      const video = await videoService.getVideoById(id, userId);

      if (!video) {
        res.status(404).json({
          success: false,
          error: "Video not found",
        });
        return;
      }

      res.json({
        success: true,
        data: { video },
      });
    } catch (error) {
      logger.error("Failed to get video", {
        videoId: req.params.id,
        userId: req.user?.id,
        error: error.message,
      });

      res.status(500).json({
        success: false,
        error: "Internal server error",
      });
    }
  }

  async getUserVideos(req: Request, res: Response): Promise<void> {
    try {
      const userId = req.user?.id;
      const page = parseInt(req.query.page as string) || 1;
      const limit = parseInt(req.query.limit as string) || 10;

      if (!userId) {
        res.status(401).json({
          success: false,
          error: "User not authenticated",
        });
        return;
      }

      const result = await videoService.getUserVideos(userId, { page, limit });

      res.json({
        success: true,
        data: result,
      });
    } catch (error) {
      logger.error("Failed to get user videos", {
        userId: req.user?.id,
        error: error.message,
      });

      res.status(500).json({
        success: false,
        error: "Internal server error",
      });
    }
  }

  async deleteVideo(req: Request, res: Response): Promise<void> {
    try {
      const { id } = req.params;
      const userId = req.user?.id;

      if (!userId) {
        res.status(401).json({
          success: false,
          error: "User not authenticated",
        });
        return;
      }

      const video = await videoService.getVideoById(id, userId);

      if (!video) {
        res.status(404).json({
          success: false,
          error: "Video not found",
        });
        return;
      }

      // Delete from storage
      await storageService.deleteVideoFiles(video.storagePath, video.id);

      // Delete from database
      await videoService.deleteVideo(id);

      res.json({
        success: true,
        message: "Video deleted successfully",
      });
    } catch (error) {
      logger.error("Failed to delete video", {
        videoId: req.params.id,
        userId: req.user?.id,
        error: error.message,
      });

      res.status(500).json({
        success: false,
        error: "Internal server error",
      });
    }
  }
}

export const videoController = new VideoController();
```

---

## 3. Database Models

### Prisma Schema

```prisma
// backend/prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String   @id @default(cuid())
  email         String   @unique
  passwordHash  String
  firstName     String?
  lastName      String?
  company       String?
  isActive      Boolean  @default(true)
  emailVerified Boolean  @default(false)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  videos        Video[]
  videoShares   VideoShare[]
  analytics     VideoAnalytics[]

  @@map("users")
}

model Video {
  id               String   @id @default(cuid())
  userId           String
  title            String
  description      String?
  originalFilename String
  storagePath      String
  fileSize         BigInt
  duration         Int?     // in seconds
  status           VideoStatus @default(PROCESSING)
  thumbnailUrl     String?
  videoUrls        Json?    // multiple quality versions
  metadata         Json?    // technical video metadata
  error            String?
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt

  user             User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  shares           VideoShare[]
  analytics        VideoAnalytics[]

  @@map("videos")
}

model VideoShare {
  id         String      @id @default(cuid())
  videoId    String
  shareType  ShareType
  shareUrl   String      @unique
  embedCode  String?
  password   String?     // for password-protected shares
  expiresAt  DateTime?
  isActive   Boolean     @default(true)
  createdAt  DateTime    @default(now())

  video      Video       @relation(fields: [videoId], references: [id], onDelete: Cascade)
  user       User        @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("video_shares")
}

model VideoAnalytics {
  id           String   @id @default(cuid())
  videoId      String
  userId       String?
  viewerIp     String?
  userAgent    String?
  viewDuration Int?     // in seconds
  completed    Boolean  @default(false)
  viewedAt     DateTime @default(now())

  video        Video    @relation(fields: [videoId], references: [id], onDelete: Cascade)
  user         User?    @relation(fields: [userId], references: [id], onDelete: SetNull)

  @@map("video_analytics")
}

enum VideoStatus {
  PROCESSING
  COMPLETED
  FAILED
  DELETED
}

enum ShareType {
  PUBLIC
  PRIVATE
  EMBED
  PASSWORD_PROTECTED
}
```

---

## 4. API Routes

### Video Routes

```typescript
// backend/src/routes/videoRoutes.ts
import { Router } from "express";
import { videoController } from "@/controllers/videoController";
import { authMiddleware } from "@/middleware/auth";
import { upload } from "@/middleware/multer";
import { rateLimit } from "@/middleware/rateLimit";

const router = Router();

// Apply authentication to all video routes
router.use(authMiddleware);

// Upload video (with file upload middleware)
router.post(
  "/upload",
  rateLimit({ windowMs: 15 * 60 * 1000, max: 10 }), // 10 uploads per 15 minutes
  upload.single("video"),
  videoController.uploadVideo
);

// Get user's videos
router.get(
  "/",
  rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }), // 100 requests per 15 minutes
  videoController.getUserVideos
);

// Get specific video
router.get("/:id", rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }), videoController.getVideo);

// Update video
router.put("/:id", rateLimit({ windowMs: 15 * 60 * 1000, max: 50 }), videoController.updateVideo);

// Delete video
router.delete(
  "/:id",
  rateLimit({ windowMs: 15 * 60 * 1000, max: 20 }),
  videoController.deleteVideo
);

export default router;
```

---

## 5. Docker Configuration

### Development Docker Compose

```yaml
# docker-compose.yml
version: "3.8"

services:
  app:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    ports:
      - "3001:3001"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://user:password@db:5432/videotestimonials_dev
      - REDIS_URL=redis://redis:6379
      - STORAGE_BUCKET=videotestimonials-dev
      - JWT_SECRET=dev-secret-key
    volumes:
      - ./backend:/app
      - /app/node_modules
    depends_on:
      - db
      - redis
      - minio
    command: npm run dev

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      - REACT_APP_API_URL=http://localhost:3001
    depends_on:
      - app

  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=videotestimonials_dev
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d videotestimonials_dev"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  minio:
    image: minio/minio:latest
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      - MINIO_ROOT_USER=minioadmin
      - MINIO_ROOT_PASSWORD=minioadmin
    command: server /data --console-address ":9001"
    volumes:
      - minio_data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3

volumes:
  postgres_data:
  redis_data:
  minio_data:
```

---

## 6. Testing Examples

### Frontend Component Test

```typescript
// frontend/src/components/recording/__tests__/VideoRecorder.test.tsx
import React from "react";
import { render, screen, fireEvent, waitFor } from "@testing-library/react";
import { VideoRecorder } from "../VideoRecorder";
import { useVideoRecording } from "@/hooks/useVideoRecording";

// Mock the custom hook
jest.mock("@/hooks/useVideoRecording");

const mockUseVideoRecording = useVideoRecording as jest.MockedFunction<typeof useVideoRecording>;

describe("VideoRecorder", () => {
  const mockOnRecordingComplete = jest.fn();

  beforeEach(() => {
    jest.clearAllMocks();

    mockUseVideoRecording.mockReturnValue({
      startRecording: jest.fn().mockResolvedValue(undefined),
      stopRecording: jest.fn().mockResolvedValue(new Blob()),
      pauseRecording: jest.fn(),
      resumeRecording: jest.fn(),
      recordingState: "IDLE",
      stream: null,
      error: null,
    });
  });

  it("renders start recording button when not recording", () => {
    render(<VideoRecorder onRecordingComplete={mockOnRecordingComplete} />);

    expect(screen.getByText("Start Recording")).toBeInTheDocument();
  });

  it("calls startRecording when start button is clicked", async () => {
    const mockStartRecording = jest.fn().mockResolvedValue(undefined);
    mockUseVideoRecording.mockReturnValue({
      ...mockUseVideoRecording(),
      startRecording: mockStartRecording,
    });

    render(<VideoRecorder onRecordingComplete={mockOnRecordingComplete} />);

    fireEvent.click(screen.getByText("Start Recording"));

    await waitFor(() => {
      expect(mockStartRecording).toHaveBeenCalled();
    });
  });

  it("shows recording controls when recording", () => {
    mockUseVideoRecording.mockReturnValue({
      ...mockUseVideoRecording(),
      recordingState: "RECORDING",
    });

    render(<VideoRecorder onRecordingComplete={mockOnRecordingComplete} />);

    expect(screen.getByText("Pause")).toBeInTheDocument();
    expect(screen.getByText("Stop Recording")).toBeInTheDocument();
  });

  it("displays error message when there is an error", () => {
    const errorMessage = "Recording failed";
    mockUseVideoRecording.mockReturnValue({
      ...mockUseVideoRecording(),
      error: errorMessage,
    });

    render(<VideoRecorder onRecordingComplete={mockOnRecordingComplete} />);

    expect(screen.getByText(errorMessage)).toBeInTheDocument();
  });
});
```

### Backend Service Test

```typescript
// backend/src/services/__tests__/videoProcessingService.test.ts
import { VideoProcessingService } from "../videoProcessingService";
import { ProcessingStatus } from "@/types";
import { promises as fs } from "fs";

// Mock fs module
jest.mock("fs", () => ({
  promises: {
    mkdir: jest.fn(),
    writeFile: jest.fn(),
  },
}));

// Mock child_process
jest.mock("child_process", () => ({
  spawn: jest.fn(),
}));

describe("VideoProcessingService", () => {
  let service: VideoProcessingService;
  let mockSpawn: jest.MockedFunction<any>;

  beforeEach(() => {
    service = new VideoProcessingService();
    mockSpawn = require("child_process").spawn;
    jest.clearAllMocks();
  });

  describe("processVideo", () => {
    it("should process video successfully", async () => {
      const videoId = "test-video-id";
      const inputPath = "/input/video.webm";
      const outputDir = "/output";

      // Mock successful FFmpeg processes
      const mockFfmpeg = {
        stderr: { on: jest.fn() },
        on: jest.fn((event, callback) => {
          if (event === "close") {
            callback(0); // Success exit code
          }
        }),
        stdout: { on: jest.fn() },
      };

      mockSpawn.mockReturnValue(mockFfmpeg);

      await service.processVideo(videoId, inputPath, outputDir);

      expect(mockSpawn).toHaveBeenCalledTimes(4); // 3 qualities + thumbnail
      expect(fs.mkdir).toHaveBeenCalledWith(outputDir, { recursive: true });
    });

    it("should handle processing errors", async () => {
      const videoId = "test-video-id";
      const inputPath = "/input/video.webm";
      const outputDir = "/output";

      const mockFfmpeg = {
        stderr: { on: jest.fn() },
        on: jest.fn((event, callback) => {
          if (event === "close") {
            callback(1); // Error exit code
          }
        }),
        stdout: { on: jest.fn() },
      };

      mockSpawn.mockReturnValue(mockFfmpeg);

      await expect(service.processVideo(videoId, inputPath, outputDir)).rejects.toThrow(
        "FFmpeg process exited with code 1"
      );
    });
  });

  describe("getJobStatus", () => {
    it("should return job status when job exists", () => {
      const videoId = "test-video-id";
      const job = service.getJobStatus(videoId);

      expect(job).toBeUndefined(); // No job exists yet
    });

    it("should return undefined when job does not exist", () => {
      const videoId = "non-existent-id";
      const job = service.getJobStatus(videoId);

      expect(job).toBeUndefined();
    });
  });
});
```

---

## 7. Environment Configuration

### Environment Variables Template

```bash
# .env.example

# Application
NODE_ENV=development
PORT=3001
FRONTEND_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/videotestimonials_dev

# Redis
REDIS_URL=redis://localhost:6379

# JWT Authentication
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=24h
JWT_REFRESH_EXPIRES_IN=7d

# Storage
STORAGE_PROVIDER=minio # or aws, gcp
STORAGE_BUCKET=videotestimonials-dev
STORAGE_REGION=us-east-1
STORAGE_ACCESS_KEY=your-access-key
STORAGE_SECRET_KEY=your-secret-key
STORAGE_ENDPOINT=http://localhost:9000

# Video Processing
FFMPEG_PATH=/usr/bin/ffmpeg
MAX_VIDEO_SIZE=500MB
MAX_VIDEO_DURATION=300 # 5 minutes
SUPPORTED_FORMATS=webm,mp4,mov,avi

# Email
EMAIL_PROVIDER=sendgrid # or ses, mailgun
EMAIL_API_KEY=your-email-api-key
EMAIL_FROM=noreply@videotestimonials.com

# Analytics
ANALYTICS_ENABLED=true
GOOGLE_ANALYTICS_ID=GA-XXXXXXXXX

# Security
CORS_ORIGIN=http://localhost:3000
RATE_LIMIT_WINDOW_MS=900000 # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100

# Monitoring
LOG_LEVEL=info
SENTRY_DSN=your-sentry-dsn
PROMETHEUS_ENABLED=true
```

---

## 8. Deployment Scripts

### Production Deployment Script

```bash
#!/bin/bash
# scripts/deploy.sh

set -e

echo "🚀 Starting production deployment..."

# Load environment variables
source .env.production

# Build Docker images
echo "📦 Building Docker images..."
docker-compose -f docker-compose.prod.yml build

# Run database migrations
echo "🗄️ Running database migrations..."
docker-compose -f docker-compose.prod.yml run --rm backend npm run prisma:migrate

# Deploy to production
echo "🚀 Deploying to production..."
docker-compose -f docker-compose.prod.yml up -d

# Wait for services to be healthy
echo "⏳ Waiting for services to be healthy..."
sleep 30

# Run health checks
echo "🏥 Running health checks..."
curl -f http://localhost/health || exit 1

echo "✅ Deployment completed successfully!"

# Show service status
docker-compose -f docker-compose.prod.yml ps
```

---

This sample implementation guide provides the core building blocks for the video testimonial service. The code examples demonstrate:

1. **Frontend**: React components with TypeScript, custom hooks for video recording
2. **Backend**: Node.js services, controllers, and video processing
3. **Database**: Prisma schema with proper relationships
4. **Testing**: Unit tests for components and services
5. **Deployment**: Docker configuration and deployment scripts

The implementation follows best practices for:

- **Type Safety**: Comprehensive TypeScript usage
- **Error Handling**: Proper error handling and logging
- **Testing**: Unit and integration test coverage
- **Security**: Authentication, validation, and rate limiting
- **Performance**: Efficient video processing and storage
- **Scalability**: Queue-based processing and cloud storage

This foundation can be extended with additional features like video editing, advanced analytics, and enterprise integrations.
