[DateInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateInsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailNoMessage() {
		Date valueA = new Date(123000);
		Date valueMin = new Date(122000);
		Date valueMax = new Date(124000);
		try
		{
			if(checker.isDateInside(this, valueA, valueMin, valueMax))
			{
				failer.failDateInside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailMessage() {
		Date valueA = new Date(123000);
		Date valueMin = new Date(124000);
		Date valueMax = new Date(122000);
		try
		{
			if(checker.isDateInside(this, valueA, valueMin, valueMax))
			{
				failer.failDateInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testComparableInsideNoFail() {
		Date valueA = new Date(125000);
		Date valueMin = new Date(123000);
		Date valueMax = new Date(124000);
		if(checker.isDateInside(this, valueA, valueMin, valueMax))
		{
			failer.failDateInside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMin() {
		Date valueA = new Date(Long.MIN_VALUE);
		Date valueMin = valueA;
		Date valueMax = valueA;
		try
		{
			if(checker.isDateInside(this, valueA, valueMin, valueMax))
			{
				failer.failDateInside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMax() {
		Date valueA = new Date(Long.MAX_VALUE);
		Date valueMin = valueA;
		Date valueMax = valueA;
		try
		{
			if(checker.isDateInside(this, valueA, valueMin, valueMax))
			{
				failer.failDateInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testDateInsideFailMinusZeroVsZero() {
		Date valueA = new Date(-0);
		Date valueMin = new Date(0);
		Date valueMax = new Date(0);
		try
		{
			if(checker.isDateInside(this, valueA, valueMin, valueMax))
			{
				failer.failDateInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;
		}
	}

***

*DateInsideTest.testComparableInsideFailNoMessage: Date 'valueA'(Thu Jan 01 01:02:03 CET 1970) is inside Date range [Thu Jan 01 01:02:02 CET 1970;Thu Jan 01 01:02:04 CET 1970].*

*DateInsideTest.testComparableInsideFailComparableMax: Date 'valueA'(Sun Aug 17 08:12:55 CET 292278994) is inside Date range [Sun Aug 17 08:12:55 CET 292278994;Sun Aug 17 08:12:55 CET 292278994]. Extra info goes here.*

*DateInsideTest.testComparableInsideFailComparableMin: Date 'valueA'(Sun Dec 02 17:47:04 CET 292269055) is inside Date range [Sun Dec 02 17:47:04 CET 292269055;Sun Dec 02 17:47:04 CET 292269055].*

*DateInsideTest.testDateInsideFailMinusZeroVsZero: Date 'valueA'(Thu Jan 01 01:00:00 CET 1970) is inside Date range [Thu Jan 01 01:00:00 CET 1970;Thu Jan 01 01:00:00 CET 1970]. Extra info goes here.*

*DateInsideTest.testComparableInsideFailMessage: Date 'valueA'(Thu Jan 01 01:02:03 CET 1970) is inside Date range [Thu Jan 01 01:02:04 CET 1970;Thu Jan 01 01:02:02 CET 1970]. Extra info goes here.*