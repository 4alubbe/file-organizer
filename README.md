# file-organizer
import os
import shutil
FOLDER_PATH=r"C:\Users\YourName\Downloads"
FILE_TYPES={
    "Images": [".jpg", ".jpeg", ".png", ".gif"],
    "Documents": [".pdf", ".docx", ".doc", ".txt", ".xlsx"],
    "Videos": [".mp4", ".mkv", ".avi"],
    "Music": [".mp3", ".wav"],
    "Archives": [".zip", ".rar"]
}
def organize_folder(FOLDER_PATH):
    if not os.path.exist(FOLDER_PATH):
        print("folder does not exist!")
        return
        for filename in os.listdir(FOLDER_PATH):
            file_path = os.path.join(folder_path, filename)
            if os.path.isdir(file_path):
                continue
                _,extension = os.path.splitext(filename)
                extension = extension.lower()
                moved = False
for folder_name, extensions in FILE_TYPES.items():
    if extension in extensions:
        destination_folder = os.path.join(folder_path, folder_name)
        if not os.path.extsts(destination_folder):
            os.makedirs(destination_folder)
            shutil.move(file_path, os.path.join(destination_folder, filename))
            print(f"Moved: {filename} - {folder_name}")
            moved = True
            break
            if not moved:
                other_folder = os.path.join(folder_path, "others")
                if not os.path.exist(other_folder):
                    os.makedirs(other_folder)
                    shutil.move(folder_path, os.path.join(other_folder, filename))
                    print(f"Moved: {filename} - Others")
                    print("Folder Organization Complete!")
                    if_name_=="_main_":
                        organize_folder(folder_path)
