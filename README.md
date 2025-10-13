[![](https://img.shields.io/badge/python-3-brightgreen.svg)](https://www.python.org/downloads/)
[![](https://travis-ci.org/SpiderClub/weibospider.svg?branch=master)](https://travis-ci.org/SpiderClub/weibospider)
[![codecov](https://codecov.io/gh/SpiderClub/weibospider/branch/master/graph/badge.svg)](https://codecov.io/gh/SpiderClub/weibospider)
[![GitHub issues](https://img.shields.io/github/issues/SpiderClub/weibospider.svg?style=plastic)](https://github.com/SpiderClub/weibospider/issues)
[![](https://img.shields.io/badge/Say%20Thanks-!-1EAEDB.svg)](https://saythanks.io/to/ResolveWang)
[![](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 🌟 Project Highlights

* **Comprehensive Features:**
  Includes **user information crawling**, **incremental crawling of search results by keywords**, **crawling all original posts from a specified user's homepage**, **comment crawling**, and **repost relationship crawling**, etc.

* **Rich Data:**
  The **PC version** of Weibo exposes more data than the mobile version.
  Compared with other similar projects that only perform basic analysis, this project performs **much more detailed work**,
  such as parsing strategies tailored for **different `domain`s and user types**, and homepage analysis strategies for each.

* **Stable Operation:**
  This project can **run stably for long periods**.

  * All network requests were manually analyzed via packet capture, without relying on any automated login or scraping tools — ensuring stability and predictable speed.
  * Thresholds are carefully configured to keep accounts safe.
    (**However, it is not recommended to use your main Weibo account.**)
  * The project gracefully handles login failures or account bans by automatically freezing accounts, retrying failed tasks, and ensuring every request remains valid.
  * Extensive exception detection and handling ensure nearly all parsing and crawling errors are caught. Many parsing routines were written to collect complete and accurate data.

* **High Reusability and Extensibility:**
  The code is well-documented and modular, making it easy to read and extend.
  Even if the current version doesn’t fully meet your needs, you can easily build additional functionality on top of it —
  the project already includes extensive groundwork for **Weibo data extraction and template parsing**.

* **Actively Maintained:**
  The project has been in active development for over a year and continues to be updated regularly.

* **Rich Documentation Support:**
  Visit the [Wiki](https://github.com/ResolveWang/WeiboSpider/wiki) to read **all documentation**.
  If your issue isn’t covered there, feel free to open an issue — maintainers actively respond.

---

## 🐙 Quick Start

1. Read [Project Environment Setup](https://github.com/ResolveWang/WeiboSpider/wiki/%E5%88%86%E5%B8%83%E5%BC%8F%E7%88%AC%E8%99%AB%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE) to configure the required environment.

2. Go to the [Releases](https://github.com/ResolveWang/weibospider/releases) page and download a stable version.

3. Extract the downloaded archive and `cd` into its directory.

4. Install dependencies:

   * If you prefer to use a virtual environment, run `source env.sh`.
   * If you want to use your system Python environment, run `pip3 install -r requirements.txt`.

5. Edit the configuration file [config/spider.yaml](config/spider.yaml):

   * Set up MySQL and Redis connection details
   * Configure **Yundama** login info (you need to register and recharge)
   * Configure email alerts
   * You can also adjust crawling intervals and thresholds — see the file comments for details.

6. Create a MySQL database named `weibo`, then run `python config/create_all.py` to generate the required tables.

   * For versions **v1.7.2 and earlier**, run `python create_all.py` instead.

7. (*Optional*, added in **v1.7.3**)
   If you want to configure crawl keywords and other parameters via a **Web UI**, modify the `DATABASES` section in [admin/weibo_admin/settings.py](./admin/weibo_admin/settings.py).
   Then run:

   ```shell
   python admin/manage.py makemigrations
   python admin/manage.py migrate
   python admin/manage.py createsuperuser
   ```

   When creating the Django superuser, you’ll be prompted for a username, email, and password (e.g., `test`, `resolvewang@foxmail.com`, `weibospider2017`).
   You’ll then have access to the Django admin interface.

8. Before starting the spider, insert **Weibo account credentials** and **seed data** manually:

   * To crawl a specific user, insert their `uid` into the `seed_ids` table.
     You can find a user’s `uid` by opening their profile, viewing the source, and searching for `oid`.
   * To search for a keyword, insert it into the `keywords` table.
   * If you completed step 7, you can do this via the Web UI.
     Start the admin server:

   ```shell
   python admin/manage.py runserver 0.0.0.0:8000
   ```

   Visit `http://127.0.0.1:8000/admin`, log in with your Django superuser credentials, and configure Weibo crawling options.
   **Note:** Django’s built-in web server is **not production-grade**.
   For production, use [gunicorn](http://gunicorn.org/) or [uwsgi](https://github.com/unbit/uwsgi) with **supervisor** for process management.

9. Once configured, start the Celery workers:

   ```shell
   celery -A tasks.workers -Q login_queue,user_crawler,fans_followers,search_crawler,home_crawler worker -l info -c 1
   ```

   * The `-Q` flag defines which queues this worker handles (see [Task Descriptions](https://github.com/ResolveWang/WeiboSpider/wiki/WeibSpider%E4%B8%AD%E6%89%80%E6%9C%89%E4%BB%BB%E5%8A%A1%E5%8F%8A%E5%85%B6%E4%BD%9C%E7%94%A8%E8%AF%B4%E6%98%8E)).
   * `-c` sets concurrency, `-l` sets log level.
     You can run this command on multiple machines for **distributed crawling** — just install dependencies on each node.

10. Finally, send tasks to the workers. There are two options:

    1. Run `python first_task_execution/login_first.py` to log in (similar for other tasks).
    2. To handle **24-hour cookie expiration** and **continuous crawling**, start a Celery Beat scheduler:

       ```shell
       celery beat -A tasks.workers -l info
       ```

       Only **one beater** should run across all nodes to avoid duplicate tasks.
       The schedule is configured in [tasks/workers.py](./tasks/workers.py).

That’s it! If you encounter issues, please read the [Project Wiki](https://github.com/ResolveWang/WeiboSpider/wiki) thoroughly.
If you still have questions or run into problems, feel free to open an issue.

---

## 👍 Support the Author

If this project is useful or inspiring to you, consider supporting ongoing maintenance and development through a **small donation**.

* **WeChat Donation**

  ![](http://opqm8qbph.bkt.clouddn.com/8371514638056_.pic.jpg?imageMogr2/thumbnail/!19p)

* **Alipay Donation**

  ![](http://opqm8qbph.bkt.clouddn.com/alipay.png?imageMogr2/thumbnail/!32p)

---

## 📢 Important Notice

This project was originally developed for **information monitoring** and to **collect data for natural language processing research**.
It strictly limits crawling frequency to minimize load on Weibo’s infrastructure.

As the project evolved out of both technical and personal interest, more distributed and anti-crawling research features were added.

**Please use this project responsibly.**
You can adjust access frequency in the [configuration file](./config/spider.yaml).
Follow the principle of **“use only what you need”** — don’t overuse it or cause unnecessary strain on Weibo’s servers.

---

## ❗ Other Resources

* [Common Usage Questions](https://github.com/ResolveWang/WeiboSpider/wiki/%E9%A1%B9%E7%9B%AE%E4%BD%BF%E7%94%A8%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)
* [Additional Explanations](https://github.com/ResolveWang/WeiboSpider/wiki/%E9%A1%B9%E7%9B%AE%E8%A1%A5%E5%85%85%E8%AF%B4%E6%98%8E)
* [Project Progress](https://github.com/ResolveWang/WeiboSpider/wiki/%E9%A1%B9%E7%9B%AE%E8%AE%A1%E5%88%92%E5%92%8C%E8%BF%9B%E5%B1%95)

---

## ❤️ Acknowledgements

* Thanks to [Ask](https://github.com/ask) for the [Celery](https://github.com/celery/celery) distributed task framework and [Kenneth Reitz](https://github.com/kennethreitz) for [Requests](https://github.com/kennethreitz/requests).
* Thanks to all contributors — see the [Contributors List](./AUTHORS.rst).
* Thanks to everyone who donated — see the [Donors List](https://github.com/ResolveWang/WeiboSpider/wiki/%E6%8D%90%E8%B5%A0%E8%AF%A5%E9%A1%B9%E7%9B%AE).
* And thanks to all users who starred the repo, opened issues, or provided valuable feedback and suggestions.
