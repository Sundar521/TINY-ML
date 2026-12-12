# TINY-ML
-- TinyML-Enabled Gait Analysis: Sample SQL Solution
-- Research/demo schema; uses synthetic sample data only.

CREATE TABLE IF NOT EXISTS gait_assessments (
    assessment_id INTEGER PRIMARY KEY,
    subject_id TEXT NOT NULL,
    assessment_date TEXT,
    cadence_spm REAL,
    step_time_sec REAL,
    stride_time_sec REAL,
    knee_rom_deg REAL,
    symmetry_index REAL,
    screening_label TEXT
);

INSERT INTO gait_assessments
(assessment_id, subject_id, assessment_date, cadence_spm, step_time_sec,
 stride_time_sec, knee_rom_deg, symmetry_index, screening_label)
VALUES
(1, 'S001', '2026-12-01', 102, 0.59, 1.18, 58, 0.94, 'Normal'),
(2, 'S002', '2026-12-02', 86, 0.70, 1.40, 42, 0.81, 'KOA-associated pattern'),
(3, 'S003', '2026-12-03', 95, 0.63, 1.26, 51, 0.89, 'Normal');

-- 1. View all assessment records
SELECT * FROM gait_assessments;

-- 2. Find assessments with a KOA-associated screening pattern
SELECT subject_id, cadence_spm, knee_rom_deg, symmetry_index
FROM gait_assessments
WHERE screening_label = 'KOA-associated pattern';

-- 3. Sort assessments by knee range of motion (lowest first)
SELECT subject_id, knee_rom_deg, screening_label
FROM gait_assessments
ORDER BY knee_rom_deg ASC;

-- 4. Count records in each screening category
SELECT screening_label, COUNT(*) AS assessment_count
FROM gait_assessments
GROUP BY screening_label;

-- 5. Calculate average gait measurements
SELECT
    AVG(cadence_spm) AS average_cadence,
    AVG(step_time_sec) AS average_step_time,
    AVG(knee_rom_deg) AS average_knee_rom,
    AVG(symmetry_index) AS average_symmetry
FROM gait_assessments;

-- Note: These are illustrative synthetic records, not real patient data
-- and not clinically validated diagnostic thresholds.
