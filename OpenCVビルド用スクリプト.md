OpenCVビルド用スクリプト
-----
過去に公開した「OpenCVビルド用スクリプト」をプラットフォーム，OpenCVバージョン毎にまとめました．

- [Windows](#windows)
- [Linux](#linux)

-----

<a name="windows"></a>
# Windows
## 2.4.x
| OpenCV<br>バージョン | Visual<br>Studio | その他 | ビルド用スクリプト |
|:--|:--|:--|:--|
| 2.4.9 | VS2012 | CUDA有効 | [opencv2.4.9_build_vs2012_x64.bat](https://gist.github.com/atinfinity/4e2f831cd078294cd541) |
| 2.4.10.1 | VS2012 | CUDA有効 | [opencv2.4.10.1_build_vs2012_x64.bat](https://gist.github.com/atinfinity/2ce87cbc5d651b58bee5) |

## 3.x
### 3.0
| OpenCV<br>バージョン | Visual<br>Studio | その他 | ビルド用スクリプト |
|:--|:--|:--|:--|
| 3.0-alpha | VS2012 | CUDA有効 | [opencv3.0-alpha_build_vs2012_x64.bat](https://gist.github.com/atinfinity/89d50a69f60b2a94aef3) |
| 3.0-beta | VS2012 | CUDA有効 | [opencv3.0-beta_build_vs2012_x64.bat](https://gist.github.com/atinfinity/4e329a8a821c61f3a956) |
| 3.0-rc1 | VS2012 | CUDA有効 | [opencv3.0-rc1_build_vs2012_x64.bat](https://gist.github.com/atinfinity/73ef649afbf2b8b44d0f) |
| 3.0 | VS2013 | CUDA有効 | [opencv3.0_build_vs2013_x64.bat](https://gist.github.com/atinfinity/89f39a270273ec5125de) |
| 3.0 | VS2013 | Qt5有効 | [opencv3.0_build_vs2013_x64-with-qt-without-cuda.bat](https://gist.github.com/atinfinity/93c933418e6e1966f697) |
| 3.0 | VS2013 | Qt5有効<br>CUDA有効 | [opencv3.0_build_vs2013_x64-with-qt5.bat](https://gist.github.com/atinfinity/de6863d1c482cc307725) |

### 3.1
| OpenCV<br>バージョン | Visual<br>Studio | その他 | ビルド用スクリプト |
|:--|:--|:--|:--|
| 3.1 | VS2013 | Qt5有効 | [opencv3.1_build_vs2013_x64-with-qt5-without-cuda.bat](https://gist.github.com/atinfinity/b2476ff362b16057b94a) |
| 3.1 | VS2013 | Qt5有効<br>CUDA有効 | [opencv3.1_build_vs2013_x64-with-qt5.bat](https://gist.github.com/atinfinity/69b76a5cab148fd1e2aa) |
| 3.1 | VS2015 | | [opencv3.1_build_vs2015_x64.bat](https://gist.github.com/atinfinity/cf30cefc56b54476d76b) |

### 3.2
| OpenCV<br>バージョン | Visual<br>Studio | その他 | ビルド用スクリプト |
|:--|:--|:--|:--|
| 3.2 | VS2015 | | [opencv3.2_build_vs2015_x64.bat](https://gist.github.com/atinfinity/ca7c6890bb231124a37a771a8d62fe06) |
| 3.2 | VS2015 | CUDA有効 | [opencv3.2_build_vs2015_x64-with-cuda.bat](https://gist.github.com/atinfinity/97f58b63683bac3fcb73da49b65a69ad) |

### 3.3
| OpenCV<br>バージョン | Visual<br>Studio | その他 | ビルド用スクリプト |
|:--|:--|:--|:--|
| 3.3 | VS2015 | | [opencv3.3_build_vs2015_x64.bat](https://gist.github.com/atinfinity/71575df5f55b74d5dfa71aba5f91a32d) |
| 3.3 | VS2015 | CUDA有効 | [opencv3.3_build_vs2015_x64-with-cuda.bat](https://gist.github.com/atinfinity/b0d32df89e59fa424e4c05801dee134c) |

<a name="linux"></a>
# Linux
## 2.4.x
### 2.4.9
| OpenCV<br>バージョン | ディストリビューション | ビルド用スクリプト |
|:--|:--|:--|
| 2.4.9 | CentOS 6.5 | [opencv2.4.9_build-centos6.5.sh](https://gist.github.com/atinfinity/0b828222291992dd5873) |
| 2.4.9 | Ubuntu14.10 | [opencv2.4.9_build-ubuntu14.10.sh](https://gist.github.com/atinfinity/259249a2ef787e358e72) |

## 3.x
### 3.0
| OpenCV<br>バージョン | ディストリビューション | ビルド用スクリプト |
|:--|:--|:--|
| 3.0-rc1 | Ubuntu14.10 | [opencv3.0-rc1_build-ubuntu14.10.sh](https://gist.github.com/atinfinity/65dcb0e6da4f3c5d6156) |
| 3.0 | Ubuntu15.04 | [opencv3.0_build-ubuntu15.04.sh](https://gist.github.com/atinfinity/aa0d4efb98837abd39bb) |

### 3.1
| OpenCV<br>バージョン | ディストリビューション | ビルド用スクリプト |
|:--|:--|:--|
| 3.1 | Ubuntu15.04 | [opencv3.1_build-ubuntu15.04.sh](https://gist.github.com/atinfinity/8d6a27b6a018e927ed0d) |
| 3.1 | Ubuntu16.04 | [opencv3.1_build-ubuntu16.04.sh](https://gist.github.com/atinfinity/28bbaf5b656e7a2b4aecfdc86521fc51) |
| 3.1 | Ubuntu16.04 | [opencv3.1_build-ubuntu16.04_with_cuda.sh](https://gist.github.com/atinfinity/1c7d9d66caaee6e2b17e7c20afe65ac6) |

### 3.2
| OpenCV<br>バージョン | ディストリビューション | ビルド用スクリプト |
|:--|:--|:--|
| 3.2 | Ubuntu16.04 | [opencv3.2_build-ubuntu16.04.sh](https://gist.github.com/atinfinity/0aea057af98dcf5a838da23becfdffbe) |