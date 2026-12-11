import csv
from pathlib import Path
from collections import defaultdict


def analyze_folder(folder):
  stats = defaultdict(lambda: {"count": 0, "size": 0})
  total_files = 0
  total_size = 0

  for file_path in folder.rglob("*"):
      if not file_path.is_file():
          continue

      try:
          size = file_path.stat().st_size
          extension = file_path.suffix.lower() or "[no extension]"

          stats[extension]["count"] += 1
          stats[extension]["size"] += size

          total_files += 1
          total_size += size

      except OSError:
          continue

  return stats, total_files, total_size


def format_size(size):
  units = ["B", "KB", "MB", "GB", "TB"]

  for unit in units:
      if size < 1024 or unit == "TB":
          return f"{size:.2f} {unit}"
      size /= 1024

  return f"{size:.2f} TB"


def display_stats(stats, total_files, total_size):
  print("\n=== File Extension Statistics ===")
  print("-" * 55)

  if not stats:
      print("No files found.")
      return

  print(f"{'Extension':<20} {'Count':<10} {'Size':<15}")
  print("-" * 55)

  for extension, data in sorted(
      stats.items(),
      key=lambda item: item[1]["size"],
      reverse=True
  ):
      print(
          f"{extension:<20} "
          f"{data['count']:<10} "
          f"{format_size(data['size']):<15}"
      )

  print("-" * 55)
  print(f"Total files: {total_files}")
  print(f"Total size: {format_size(total_size)}")


def export_csv(stats):
  output = Path("file_statistics.csv")

  with output.open("w", newline="", encoding="utf-8") as file:
      writer = csv.writer(file)

      writer.writerow(["Extension", "File Count", "Size (Bytes)"])

      for extension, data in sorted(stats.items()):
          writer.writerow([
              extension,
              data["count"],
              data["size"]
          ])

  print(f"\nCSV report saved to: {output.resolve()}")


def main():
  print("=== File Extension Analyzer ===")

  folder_input = input("Enter folder path: ").strip()
  folder = Path(folder_input).expanduser()

  if not folder.exists() or not folder.is_dir():
      print("Error: Invalid folder path.")
      return

  print("\nAnalyzing files...")

  stats, total_files, total_size = analyze_folder(folder)

  display_stats(stats, total_files, total_size)

  if stats:
      choice = input("\nExport results to CSV? (y/n): ").lower()

      if choice == "y":
          export_csv(stats)

  print("\nAnalysis completed!")


if __name__ == "__main__":
  main()
