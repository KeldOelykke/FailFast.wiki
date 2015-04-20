[UuidInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidInsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailNoMessage() {
		UUID valueA = new UUID(0, 123);
		UUID valueMin = new UUID(0, 122);
		UUID valueMax = new UUID(0, 124);
		try
		{
			if(checker.isUuidInside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidInside(this, "valueA");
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
		UUID valueA = new UUID(0, 123);
		UUID valueMin = new UUID(0, 124);
		UUID valueMax = new UUID(0, 122);
		try
		{
			if(checker.isUuidInside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidInside(this, "valueA", "Extra info goes here");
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
		UUID valueA = new UUID(0, 1241);
		UUID valueMin = new UUID(0, 123);
		UUID valueMax = new UUID(0, 124);
		if(checker.isUuidInside(this, valueA, valueMin, valueMax))
		{
			failer.failUuidInside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMin() {
		UUID valueA = new UUID(Long.MIN_VALUE, Long.MIN_VALUE);
		UUID valueMin = valueA;
		UUID valueMax = valueA;
		try
		{
			if(checker.isUuidInside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidInside(this, "valueA");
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
		UUID valueA = new UUID(Long.MAX_VALUE, Long.MAX_VALUE);
		UUID valueMin = valueA;
		UUID valueMax = valueA;
		try
		{
			if(checker.isUuidInside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidInside(this, "valueA", "Extra info goes here");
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
	public void testUuidInsideFailMinusZeroVsZero() {
		UUID valueA = new UUID(0, -0);
		UUID valueMin = new UUID(0, 0);
		UUID valueMax = new UUID(0, 0);
		try
		{
			if(checker.isUuidInside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidInside(this, "valueA", "Extra info goes here");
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

*UuidInsideTest.testComparableInsideFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007b) is inside UUID range [00000000-0000-0000-0000-00000000007a;00000000-0000-0000-0000-00000000007c].*

*UuidInsideTest.testComparableInsideFailComparableMax: UUID 'valueA'(7fffffff-ffff-ffff-7fff-ffffffffffff) is inside UUID range [7fffffff-ffff-ffff-7fff-ffffffffffff;7fffffff-ffff-ffff-7fff-ffffffffffff]. Extra info goes here.*

*UuidInsideTest.testComparableInsideFailComparableMin: UUID 'valueA'(80000000-0000-0000-8000-000000000000) is inside UUID range [80000000-0000-0000-8000-000000000000;80000000-0000-0000-8000-000000000000].*

*UuidInsideTest.testUuidInsideFailMinusZeroVsZero: UUID 'valueA'(00000000-0000-0000-0000-000000000000) is inside UUID range [00000000-0000-0000-0000-000000000000;00000000-0000-0000-0000-000000000000]. Extra info goes here.*

*UuidInsideTest.testComparableInsideFailMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007b) is inside UUID range [00000000-0000-0000-0000-00000000007c;00000000-0000-0000-0000-00000000007a]. Extra info goes here.*
