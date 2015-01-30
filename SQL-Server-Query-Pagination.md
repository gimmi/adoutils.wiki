Here is the code:

```cs
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using ADOUtils;

namespace MyApp
{
    public interface IPagedResult<T>
    {
        ResultPage<T> FetchPage(int skip, int take);
        ICollection<T> Fetch();
    }

    public class ResultPage<T>
    {
        public bool HasNextPage { get; set; }
        public int NextSkip { get; set; }
        public bool HasPrevPage { get; set; }
        public int PrevSkip { get; set; }
        public ICollection<T> Results { get; set; }
    }

    public class SqlServerPagedResult<T> : IPagedResult<T>
    {
        private readonly Func<IDataRecord, T> _converter;
        private readonly IDatabase _db;
        private readonly Dictionary<string, object> _pars;
        private readonly string _sql;

        public SqlServerPagedResult(IDatabase db, string sql, Dictionary<string, object> pars, Func<IDataRecord, T> converter)
        {
            _db = db;
            _sql = sql;
            _pars = pars;
            _converter = converter;
        }

        public ResultPage<T> FetchPage(int skip, int take)
        {
            _pars["skip"] = skip;
            _pars["take"] = take + 1;
            var result = _db.Query(String.Concat(_sql, " OFFSET @skip ROWS FETCH NEXT @take ROWS ONLY"), _pars)
                .Select(_converter)
                .ToArray();

            return new ResultPage<T> {
                Results = result.Take(take).ToArray(),
                HasNextPage = result.Length > take,
                NextSkip = result.Length > take ? skip + take : 0,
                HasPrevPage = skip > 0,
                PrevSkip = Math.Max(skip - take, 0)
            };
        }

        public ICollection<T> Fetch()
        {
            return _db.Query(_sql, _pars)
                .Select(_converter)
                .ToArray();
        }
    }
}
```

An the tests:

```cs
using System.Collections.Generic;
using ADOUtils;
using AumService.Infrastructure.QueryPagination;
using NUnit.Framework;

namespace MyApp
{
    public class SqlServerPagedResultTest
    {
        private SqlServerPagedResult<string> _sut;
        private Database _db;

        [SetUp]
        public void SetUp()
        {
            _db = TestUtils.CreateDatabase();
            _db.BeginTransaction();
            TestUtils.DropData(_db);
            TestUtils.InsertSoftwares(_db, "sw1");
            TestUtils.InsertSoftwares(_db, "sw2");
            TestUtils.InsertSoftwares(_db, "sw3");
            TestUtils.InsertSoftwares(_db, "sw4");
            TestUtils.InsertSoftwares(_db, "sw5");
            TestUtils.InsertSoftwares(_db, "sw6");

            _sut = new SqlServerPagedResult<string>(_db, "SELECT * FROM Softwares ORDER BY SoftwareName", new Dictionary<string, object>(), r => r.Get<string>("SoftwareName"));
        }

        [TearDown]
        public void TearDown()
        {
            _db.Dispose();
        }

        [Test]
        public void Should_fetch_5_records()
        {
            var actual = _sut.FetchPage(0, 5);
            Assert.That(actual.Results, Is.EquivalentTo(new[] {"sw1", "sw2", "sw3", "sw4", "sw5"}));
            Assert.That(actual.HasNextPage, Is.True);
            Assert.That(actual.NextSkip, Is.EqualTo(5));
            Assert.That(actual.HasPrevPage, Is.False);
            Assert.That(actual.PrevSkip, Is.EqualTo(0));
        }

        [Test]
        public void Should_fetch_last_page()
        {
            var actual = _sut.FetchPage(4, 2);
            Assert.That(actual.Results, Is.EquivalentTo(new[] {"sw5", "sw6"}));
            Assert.That(actual.HasNextPage, Is.False);
            Assert.That(actual.NextSkip, Is.EqualTo(0));
            Assert.That(actual.HasPrevPage, Is.True);
            Assert.That(actual.PrevSkip, Is.EqualTo(2));
        }

        [Test]
        public void Should_fetch_7_records_with_larger_page()
        {
            var actual = _sut.FetchPage(0, 11);
            Assert.That(actual.Results, Is.EquivalentTo(new[] { "sw1", "sw2", "sw3", "sw4", "sw5", "sw6" }));
            Assert.That(actual.HasNextPage, Is.False);
            Assert.That(actual.NextSkip, Is.EqualTo(0));
            Assert.That(actual.HasPrevPage, Is.False);
            Assert.That(actual.PrevSkip, Is.EqualTo(0));
        }

        [Test]
        public void Should_fetch_all_records_with_no_paging()
        {
            Assert.That(_sut.Fetch(), Is.EquivalentTo(new[] { "sw1", "sw2", "sw3", "sw4", "sw5", "sw6" }));
        }
    }
}
```