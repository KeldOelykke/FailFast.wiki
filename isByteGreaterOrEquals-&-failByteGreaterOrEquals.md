[ByteGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		byte valueA = 125;
		byte valueB = 124;
		try
		{
			if(checker.isByteGreaterOrEquals(this, valueA, valueB))
			{
				failer.failByteGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		byte valueA = 124;
		byte valueB = -124;
		try
		{
			if(checker.isByteGreaterOrEquals(this, valueA, valueB))
			{
				failer.failByteGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableEqualsFailNoMessage() {
		byte valueA = -124;
		byte valueB = -124;
		try
		{
			if(checker.isByteGreaterOrEquals(this, valueA, valueB))
			{
				failer.failByteGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableEqualsFailMessage() {
		byte valueA = 125;
		byte valueB = 125;
		try
		{
			if(checker.isByteGreaterOrEquals(this, valueA, valueB))
			{
				failer.failByteGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterOrEqualsNoFail() {
		byte valueA = 122;
		byte valueB = 123;
		if(checker.isByteGreaterOrEquals(this, valueA, valueB))
		{
			failer.failByteGreaterOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteGreaterOrEqualsTest.testComparableEqualsFailNoMessage: Byte 'valueA'(-124) is greater than or equal to Byte 'valueB'(-124).*

*ByteGreaterOrEqualsTest.testComparableGreaterFailMessage: Byte 'valueA'(124) is greater than or equal to Byte 'valueB'(-124). Extra info goes here.*

*ByteGreaterOrEqualsTest.testComparableEqualsFailMessage: Byte 'valueA'(125) is greater than or equal to Byte 'valueB'(125). Extra info goes here.*

*ByteGreaterOrEqualsTest.testComparableGreaterFailNoMessage: Byte 'valueA'(125) is greater than or equal to Byte 'valueB'(124).*
